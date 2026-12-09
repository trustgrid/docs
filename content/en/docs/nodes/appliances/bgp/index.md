---
title: BGP
linkTitle: BGP
description: BGP Server running on Trustgrid Nodes
aliases: 
  - /docs/nodes/bgp
---

## Summary
Trustgrid nodes can be configured to connect to an external BGP router to advertise and receive routes. This allows Trustgrid networks to be integrated into an existing routing fabric. 

Find **BGP** under **Network**.

## Configuration 
### Router Configuration
These are the settings used by the local BGP router.

{{<fields>}}
{{<field "Status" >}}  
Enabled/Disabled - Whether the BGP server is running on the node.{{</field >}}
{{<field "ID">}}The local IPv4 address that identifies the BGP router and binds its listener. Use the address on the interface that carries BGP.{{</field >}}
{{<field "ASN">}}The Autonomous System Number that identifies the router.{{</field >}}
{{<field "Client">}}Enable this setting to let the node initiate connections to its peers. {{</field>}}
{{<field "MED">}}Multi-Exit Discriminator sent on all exports from this router. The default is 100. Lower values are preferred when earlier BGP selection criteria are equal. Where available, click **Use default** and save to remove a custom value. In raw configuration, `med` takes precedence over the legacy `localPreference` key.{{</field>}}
{{</fields>}}

{{<tgimg src="bgp-config.png" caption="BGP router settings" alt="table with BGP router settings" width="40%">}}


### Peer Group Configuration
This page is used to configure BGP peers that this router will establish connections with. All peers associated with the group share the same Export and Import settings.

To add a new group:
1. Click **+Add Peer Group** and enter a name. The name is required.
1. Click Add. 
{{<tgimg src="add-peer-group.png" caption="Add Peer Group button" width="40%">}}

After your group is created you will need to:
* Add peers - these are the other BGP routers your node will connect to
* Define import policies - these limit what routes are accepted from peers
* Define export policies - these limit what routes are advertised to peers

#### Add Peers

Use the **+Add Peer** button to add a BGP peer to the group. Provide:

{{<fields>}}
{{<field "Name">}}Required name for the peer{{</field>}}
{{<field "ASN">}}The Autonomous System Number that identifies the peer identifies itself with{{</field>}}
{{<field "Secret">}} (Optional) Secret passphrase used to authenticate with the peer{{</field>}}
{{<field "IP">}}IP address that the peer can be reached at{{</field>}}
{{</fields>}}

{{<tgimg src="add-peer.png" caption="Example Add Peer Dialog" width="40%">}}

#### Define Import Policies
The BGP server on the node will only accept routes advertised by peers if they match an import policy prefix.

On the Imports panel use the **+Add Import Policy** button to add a new policy.  

{{<fields>}}
{{<field "Name">}}The user friendly name of the policy{{</field>}}
{{<field "Action">}}
* Allow - advertised routes matching the defined prefixes will be added to the local routing table
* Deny - advertised routes matching the defined prefixes prefixes will be rejected
{{</field>}}
{{<field "Description">}}(optional) Additional information describing the policy{{</field>}}
{{</fields>}}

Click on the newly created policy to **+Add Prefix** 

{{<fields>}}
{{<field "Prefix">}}CIDR notation of a network used to match with advertised routes{{</field>}}
{{<field "Exact">}} 
* Yes - Requires the advertised route to match the subnet length of the prefix defined above
* No - Allows routes with the same network but have different prefix lengths to match
{{</field>}}
{{<field "Description">}}(optional) Additional information describing the prefix {{</field>}}
{{</fields>}}

#### Define Export Policies
A BGP export policy controls which routes are advertised and sent to external BGP peers.

On the **Exports** panel use the **+Add Export Policy** to create a new policy

{{<fields>}}
{{<field "Name">}}The user friendly name of the policy{{</field>}}
{{<field "Match when node is active cluster member">}}Choose **Yes** for an **Allow** policy on an active/standby cluster. The standby can establish BGP sessions and advertise if this match is disabled. It cannot forward the resulting VPN traffic.{{</field>}}
{{<field "Action">}} Determines if matching route prefixes will be advertised or not:
* Allow - Configured prefixes will be advertised to the peer group members
* Deny - Explicitly prevent prefixes from being advertised
{{</field>}}
{{</fields>}}

Open the new policy. For a static policy, add the CIDRs in **Export Prefixes**.

{{<fields>}}
{{<field "Prefix">}}CIDR notation of a network to be advertised{{</field>}}
{{<field "Description">}}(optional) Additional information describing the prefix {{</field>}}
{{</fields>}}

#### Export reachable VPN routes

On supported nodes, select the policy's **Virtual Network**, save, then add entries under **Match Prefixes**. A match depends on a reachable route in the selected virtual network. Use **Order** to change which overlapping entry matches first.

- **Exact** advertises the configured prefix when that exact VPN route is reachable.
- **Configured** advertises the configured prefix when an exact or more-specific VPN route is reachable.
- **Matched** advertises the matching reachable VPN routes individually.
- **Combined** advertises the configured prefix and the matching reachable VPN routes.

If you enter an **Advertised Prefix** override, the mode still controls whether the entry matches. The entry advertises the override when it matches, and withdraws it when the match is lost and no other entry supplies that prefix.

## AWS Transit Gateway Connect

Set **ID** (`_bgp.id`) to the node's GRE inside IPv4 address, without the CIDR suffix. This sets the BGP listener bind address that the AWS Transit Gateway uses to dial the node. Enable **Client**, give the peer group and both AWS peers names, and restart BGP after applying the configuration.

For an active/standby cluster, condition VPN exports on the active member. Use the local BGP advertisement and a less-specific static route over inter-Region peering for regional failover. Leave MED at the default for this design. AWS compares prefix length before BGP path attributes. See [Deploy AWS Transit Gateway Connect]({{<relref "tutorials/deployments/deploy-aws/tgw-connect">}}) and [AWS route evaluation order](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html#tgw-route-evaluation-order).

## Management Tools

### Restart BGP Server
{{<tgimg src="restart-bgp.png" caption="Restart BGP button" width="40%">}}
It is sometimes necessary to completely restart the BGP server to clear any issues or force new settings to go into effect immediately. The **Restart BGP** button is available in the tools section of the BGP panel.

Once issued you should see the confirmation message: Restart request sent.
{{<tgimg src="restart-bgp-output.png" caption="BGP Restart Confirmation" width="30%">}}

### BGP Status
{{<tgimg src="bgp-status.png" caption="BGP Status button" width="40%">}}

The BGP Status tool allows you to see information about the state of BGP peering.

{{<tgimg src="bgp-status-output.png" caption="BGP Status Output" width="90%">}}
{{<fields>}}
{{<field "Status">}}Shows if the peer is actively connected or not{{</field>}}
{{<field "Connected">}}If connected, shows how long the peering has been established{{</field>}}
{{<field "ASN">}}The Autonomous System Number that identifies the router{{</field>}}
{{<field "Peer IP">}}The IP address of the peer router{{</field>}}
{{<field "Selected Exports">}}Prefixes the node selected for export to this peer. Confirm receipt and route selection on the peer. Older versions label this column **Advertised Routes**.{{</field>}}
{{<field "Applied Routes">}}Hover over the view button to see routes received from the peer that matched an [import policy](#define-import-policies) and their metrics. {{<tgimg src="bgp-applied-routes.png" width="60%">}}{{</field>}}
{{<field "Rejected Routes">}}Hover over the view button to see routes received from the peer that failed an [import policy](#define-import-policies) or another check. {{<tgimg src="bgp-rejected-routes.png" width="75%" >}} {{</field>}}
{{</fields>}}

On supported nodes, enter an IPv4 address or subnet in **Exported route contains IP or subnet** and click **Apply**. Only peers with a selected export that covers the full destination appear. For example, a `/16` can cover a `/24`. Each prefix is evaluated individually. **Reset** restores the full peer list.
