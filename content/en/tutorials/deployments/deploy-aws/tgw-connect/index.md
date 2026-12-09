---
title: Deploy AWS Transit Gateway Connect
linkTitle: TGW Connect
description: Connect a Trustgrid gateway cluster to AWS Transit Gateway over GRE and BGP, with an optional inter-Region failover path.
tags: ["aws", "bgp", "gre", "networking"]
---

AWS Transit Gateway Connect carries traffic between AWS application subnets and a Trustgrid virtual network. Each member of an active/standby Trustgrid gateway cluster has its own GRE tunnel to the regional Transit Gateway (TGW). The active member advertises reachable Trustgrid VPN prefixes over BGP. If that member changes, the advertisement moves to the new active member.

The GRE endpoints use the gateways' private LAN interfaces. Keep the WAN interfaces on their existing Trustgrid control-plane and overlay paths. A second AWS Region can provide a backup path through inter-Region TGW peering.

```mermaid
flowchart LR
    App["Application VPC"] <--> TGW["Transit Gateway"]
    TGW <-->|"GRE and BGP over the LAN VPC attachment"| Cluster["Active Trustgrid gateway"]
    Cluster <-->|"Trustgrid virtual network"| Remote["Remote site"]
```

## Before you begin

- [Deploy two Trustgrid appliance nodes in AWS]({{<relref "tutorials/deployments/deploy-aws">}}) and [configure them as an active/standby gateway cluster]({{<relref "docs/clusters">}}). Follow the AWS deployment guide for EC2 source/destination checks and cluster connectivity.
- Use appliance software that supports GRE virtual-network attachments with NAT and a Portal that supports BGP VPN export match prefixes. Check with [Trustgrid Support]({{<relref "help-center/trustgrid-support">}}) for compatible builds.
- Attach the gateway cluster to the Trustgrid virtual network that reaches the remote site. Verify the VPN route to the remote prefix and the return route before adding Connect. For that initial setup, see [Configure a Layer 3 VPN]({{<relref "tutorials/config-l3-vpn">}}).
- Use distinct, non-overlapping CIDRs for application VPCs, transport VPCs, TGW addresses, and Trustgrid overlay addresses. Each Region needs its own application subnets and overlay NAT ranges.

## Plan the addresses

This example uses an application VPC attached to the same TGW as a separate gateway transport VPC. The application subnet in Region A is `10.60.0.0/24`. The remote VPN prefix is `172.21.0.0/24`. Use your own addresses throughout.

| Setting | Gateway A1 | Gateway A2 |
| --- | --- | --- |
| Node LAN IP and AWS **Peer GRE address** | `10.50.1.11` | `10.50.1.12` |
| AWS **Transit gateway GRE Address** and Trustgrid GRE **Peer IP** | `10.254.10.11` | `10.254.10.12` |
| Connect peer **BGP Inside CIDR blocks IPv4** | `169.254.10.0/29` | `169.254.10.8/29` |
| Trustgrid GRE **Interface IP** | `169.254.10.1/29` | `169.254.10.9/29` |
| Trustgrid BGP **ID** | `169.254.10.1` | `169.254.10.9` |
| AWS BGP neighbor IPs | `169.254.10.2`, `169.254.10.3` | `169.254.10.10`, `169.254.10.11` |

The LAN subnet is `10.50.1.0/24`, its VPC router is `10.50.1.1`, and the TGW CIDR is `10.254.10.0/24`. The Trustgrid BGP ASN is `65010` and the AWS TGW ASN is `64512`. Use different ASNs for eBGP.

## 1. Create the AWS attachments and Connect peers

1. Add the TGW CIDR to the regional transit gateway. Create a **VPC** attachment for the gateway transport VPC. Select the private LAN subnet in each Availability Zone that hosts a gateway member. Attach the application VPC separately, with attachment subnets in the Availability Zones that need to reach the TGW.
2. Create a **Connect** attachment and select the gateway transport VPC attachment as its transport. Connect uses that existing VPC attachment to carry the GRE packets.
3. Create one **Connect peer** for each Trustgrid cluster member. Set **Peer GRE address** to that member's private LAN IP. Use the member's own address, since each peer remains tied to a particular gateway. Set **Peer ASN** to the Trustgrid ASN and allocate a unique, non-reserved IPv4 `/29` from `169.254.0.0/16` for each peer. Set **Transit gateway GRE Address** from the TGW CIDR or record the address AWS allocates.
4. Record the outer TGW address and both AWS BGP neighbor addresses from each Connect peer. These addresses serve different purposes. The outer address identifies the GRE endpoint. The two inside addresses provide redundant BGP sessions over that same GRE tunnel.
5. On the LAN ENI security group, allow inbound IP protocol `47` (GRE) from the outer TGW endpoint. Allow outbound GRE to that endpoint if egress is restricted. If you use network ACLs, permit GRE in both directions on the transport path. BGP TCP traffic is inside GRE. Keep any existing cluster heartbeat rules.

See [AWS Transit Gateway Connect requirements and address allocation](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-connect.html), [Create a Connect attachment](https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw-connect-attachment.html), and [Create a Connect peer](https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw-connect-peer.html).

## 2. Route traffic through the LAN

Set up these routes before creating the GRE tunnel.

| Where | Destination | Next hop or route source |
| --- | --- | --- |
| Gateway LAN subnet's VPC route table | TGW CIDR `10.254.10.0/24` and attached application subnet `10.60.0.0/24` | Regional TGW |
| Application subnet's VPC route table | Remote VPN prefix `172.21.0.0/24` | Regional TGW |
| TGW route table associated with the application VPC attachment | Remote VPN prefix `172.21.0.0/24` | Enable propagation from the Connect attachment to learn the prefix after BGP comes up |
| TGW route table associated with the Connect attachment | Application subnet `10.60.0.0/24` | Application VPC attachment, through propagation of its covering VPC CIDR or a scoped static route |

The transport attachment's subnets must have VPC-local reachability to the gateway LAN ENIs. Check route table associations and propagation explicitly if you use custom TGW route tables. See [How AWS Transit Gateway routing works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-routing).

On the Trustgrid cluster, open **Network** → **Interfaces**, select the LAN interface, and add [interface routes]({{<relref "docs/nodes/appliances/interfaces#interface-routes">}}) for the TGW CIDR and application subnets via the LAN VPC router. In this example, use `10.50.1.1` as the next hop. On both members, verify that a route lookup for that member's outer TGW endpoint selects its LAN interface and LAN IP. A more-specific route or a missing LAN route can cause the tunnel to use the WAN IP. AWS will then fail to match the packet to the Connect peer.

## 3. Configure GRE and VPN address translation

1. On each node, go to **Network** → **Tunnels** and add a [GRE tunnel]({{<relref "docs/nodes/appliances/tunnels/gre">}}). Use the same interface name, such as `tgwc1`, on both cluster members so the shared virtual network attachment can refer to it. Use that member's **Interface IP** and outer TGW **Peer IP** from the table. Select the default VRF for this design. Use an MTU that fits the underlay after GRE encapsulation. For a 1500-byte IPv4 underlay with standard GRE headers, use 1476 or lower.
2. Where you manage the raw node configuration, set the tunnel's `network.tunnels[].iface` to the LAN NIC name, such as `ens6`. The GRE form does not expose this field. The node selects the GRE source using the route to the outer peer even when `iface` is set. After the tunnel applies, verify the real outer source is the member's private LAN IP. If you change the underlay address, reapply the tunnel configuration and verify its source again.
3. Attach the GRE interface by name to the cluster's virtual network. On that attachment, add an [**Inside NAT**]({{<relref "docs/nodes/appliances/vpn/nats#inside-nats">}}) from the application subnet `10.60.0.0/24` to an overlay prefix such as `172.20.0.0/24`. Add an [**Outside NAT**]({{<relref "docs/nodes/appliances/vpn/nats#outside-nats">}}) for `172.21.0.0/24`. In this example, map it to the same CIDR so that the application uses the remote VPN addresses directly.
4. Confirm that the virtual network's [access policy]({{<relref "docs/domain/virtual-networks/access-policy">}}) allows the required traffic and that the remote site has an overlay return route to `172.20.0.0/24` through the gateway cluster. If you use [VPN Dynamic Routing]({{<relref "docs/nodes/appliances/vpn/dynamic-routing">}}), configure shared imports and exports at cluster scope. Verify the effective policy on both members.

### Attach a member tunnel by API

The cluster's **Address Translation** interface picker may omit tunnels defined on individual members. After attaching the virtual network to the cluster, use `POST /api/v2/cluster/{fqdn}/vpn/{networkName}/interface` to add the tunnel and NATs. Substitute your cluster name, network name, tunnel name, and CIDRs.

```json
{
  "interfaceName": "tgwc1",
  "insideNats": [
    { "localCidr": "10.60.0.0/24", "networkCidr": "172.20.0.0/24" }
  ],
  "outsideNats": [
    { "networkCidr": "172.21.0.0/24", "localCidr": "172.21.0.0/24" }
  ],
  "inDefaultRoute": false,
  "outDefaultRoute": false
}
```

Read back the saved attachment with `GET` on the same path and verify the tunnel and both NATs in each member's applied configuration. The cluster view may label a member-level tunnel **(DELETED INTERFACE)** if it cannot resolve the name. Use the applied member configuration to verify which tunnel the NAT uses. Send interface data to the dedicated interface endpoint. With request validation, top-level VPN create and update requests reject an `interfaces` field.

Leave node-wide IP forwarding disabled for this NAT-based design. The GRE interface's VPN attachment handles matched traffic and sends translated replies back through the tunnel. The LAN interface routes provide underlay and node reachability. Changing the tunnel can interrupt traffic and BGP while the node recreates it.

## 4. Establish BGP and export the VPN prefix

Configure [BGP]({{<relref "docs/nodes/appliances/bgp">}}) on **each node**.

1. Enable the router. Set **ID** (`_bgp.id`) to the node's GRE inside IPv4 address without the CIDR suffix. The node also binds the BGP listener to this address. A valid LAN or WAN IPv4 address can pass validation while leaving the AWS inside address without a listener.
2. Set **ASN** to the Trustgrid ASN you entered in AWS. Enable **Client** (`client: true`) so the node initiates connections. Both AWS BGP neighbors are directly reachable through the GRE inside subnet.
3. Add a named peer group. Add both AWS **inside** BGP IPs as separate peers with the AWS TGW ASN. Give each peer a name. Both the group and every peer require a non-empty name in `_bgp`.
4. In the peer group's **Exports**, add an **Allow** policy. Set **Match when node is active cluster member** to **Yes** and select your **Virtual Network**. In **Match Prefixes**, add `172.21.0.0/24` with **Exact** when an exact VPN `/24` exists. If you intentionally summarize reachable more-specific VPN routes, choose **Configured**. One reachable more-specific route can keep a summary advertised. Use that mode only when the cluster can forward traffic for the aggregate you advertise.
5. Keep BGP imports limited to the routes the design needs. This example uses LAN interface routes for application and transport reachability, so it does not require a BGP import policy.
6. After saving and confirming the node has applied the configuration, click **Restart BGP**. Do this on each member after changing `_bgp` for this setup. A restart resets that node's BGP sessions. Make changes one member at a time on a cluster carrying traffic.

Use the active-member match on both gateways. It is possible for both members to have established BGP sessions. Only the active member should advertise the reachable VPN prefixes. If both advertise an eligible path, AWS can send traffic to the standby, which cannot forward that VPN traffic.

## 5. Add inter-Region failover

Repeat the regional setup using a second TGW with its own ASN and addresses. For example, use `10.61.0.0/24` for Region B's application subnet and `172.22.0.0/24` for its overlay NAT range. Both regional clusters serve the same remote VPN prefix, `172.21.0.0/24`.

1. Create and accept an [inter-Region TGW peering attachment](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html). In each TGW route table associated with the local application VPC, keep the BGP-propagated `172.21.0.0/24` via local Connect. Add a less-specific static route, for example `172.21.0.0/16`, via the peering attachment. Reserve the covering prefix for destinations that can use the backup path. An equal-length static route would take precedence over the propagated route.
2. Associate the incoming peering attachment in each Region with a TGW route table that can reach the local Connect `/24` and the local application VPC. Keep the peering backup out of this ingress table so traffic from the peer cannot route back to it when the local `/24` is absent. In the TGW table used for traffic from Connect, add a static route to the other Region's application subnet via peering. Peering does not propagate those routes.
3. On each gateway's LAN path, add the other Region's application subnet to the node interface routes and the LAN subnet's VPC routes. On each cluster's GRE VPN attachment, configure inside NAT and access rules for **both** application subnets so a cluster can accept traffic for either Region during failover. In this example, use the same `10.60.0.0/24` → `172.20.0.0/24` and `10.61.0.0/24` → `172.22.0.0/24` mappings on both clusters. For each translated prefix, prefer the local Region's cluster on the overlay return path and configure the other cluster as a backup. Verify the effective return route switches with the forward path. A Connect outage can withdraw the AWS route while the local cluster remains reachable over the Trustgrid overlay. Include that failure in testing if the design must recover from it.
4. Confirm that the local `/24` wins in each Region in normal operation. If a Region withdraws its `/24`, the covering static route sends traffic to the other TGW. The receiving TGW uses its own Connect `/24` to reach the active gateway. The local TGW uses the `/24` again once it is advertised and installed.

### Verify forwarding and failover

Use a test application subnet before moving production traffic.

1. Open **BGP Status** on both members and check both AWS neighbor sessions. Where available, enter a destination such as `172.21.0.0/24` in **Exported route contains IP or subnet**. Confirm the active member selects the export and the standby does not. In the AWS TGW route table used by the application VPC, confirm that the propagated route is installed and targets Connect.
2. From an application host in each Region, send ICMP if permitted and open a new TCP connection to a listening service on the remote site. Check the source NAT on the remote side, the translated reply at the application side, and that the expected GRE interface carries the traffic.
3. Test a member switchover. Check that the new active member supplies the `/24` and that new application connections succeed through it.
4. Test loss of the entire regional gateway path while the application VPC and both TGWs remain available. Check that the local `/24` withdraws, the static route takes over, and new connections and replies cross peering through the other Region. Restore the regional path and confirm the `/24` and local forwarding return. Record route convergence and application recovery separately. Treat existing connections as subject to interruption during failover.

### Troubleshoot

| Symptom | Check |
| --- | --- |
| Neither BGP session establishes | Verify the GRE outer source and destination on the LAN and protocol `47` in the AWS security rules. Confirm `_bgp.id` matches the node's GRE inside IP, **Client** is enabled, and the peer IPs and ASNs match AWS. |
| BGP shows no peers | Check that the router ID is a valid IPv4 address and the group and both peers have names. Older versions can discard malformed settings and report the error only in the node log. Verify the applied configuration, then restart BGP. |
| BGP is established but the `/24` is absent | Check active membership, the selected virtual network, reachable VPN routes, and the match mode. Verify Connect propagation into the TGW table associated with the application VPC. |
| The route is installed but traffic fails | Check the GRE VPN attachment, both NAT matches, the access policy, and the overlay return route. Check the TGW table associated with Connect for the route back to the application subnet. |
| The wrong Region carries traffic | Check for an equal-length static route, a missing local advertisement, or more-specific BGP exports. Check both directions in the TGW tables associated with peering and Connect. |
