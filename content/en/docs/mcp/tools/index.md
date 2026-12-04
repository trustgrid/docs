---
title: "Available Tools"
linkTitle: "Tools"
description: "Tool groups exposed by the Trustgrid MCP server and what each tool does."
---

The Trustgrid MCP server exposes three tool groups over Streamable HTTP. Each group has its own URL path. Use `/mcp/all` to get every group on one connection.

## Available on every endpoint

| Tool | What it does |
| --- | --- |
| `get_context` | Returns the current session's organization ID and primary domain. |
| `glossary` | Defines Trustgrid terms such as node, network, flow, and route. |

## Tool groups

### codemode (`/mcp/codemode`)

This is the default group at `/mcp`. Use it to search the docs and function catalog or to combine several read queries in one sandboxed JavaScript call.

| Tool | What it does |
| --- | --- |
| `search` | Finds Trustgrid API functions, node diagnostic functions, and relevant documentation. |
| `describe` | Returns the full input and output signature for a named codemode function. |
| `code` | Runs an async JavaScript function in a sandbox. Use it to query, filter, and combine results from Trustgrid API and diagnostic functions. |
| `followUp` | Returns the next page of a cached result. Pass the `toolCallId` shown in the pagination hint. |

Functions called inside `code` are separate from the standalone tools listed below. Use `search` and `describe` to find their names and inputs. For example, `listNodes` is a codemode function and `list_nodes` is its standalone equivalent in the `read` group. To call standalone node diagnostics, include the `tools` group in your endpoint.

The codemode group requests a broad set of read OAuth scopes. See [Authentication]({{<relref "docs/mcp/authentication" >}}) for credential setup.

### read (`/mcp/read`)

These are standalone tools for a subset of the read-only Trustgrid API. The group also includes the [historical gateway telemetry tools](#historical-gateway-telemetry). It requests fewer OAuth scopes than codemode.

#### Nodes, clusters, and domains

| Tool | What it does |
| --- | --- |
| `list_nodes` | Lists nodes in the organization. |
| `get_node` | Returns a node's details. |
| `list_clusters` | Lists clusters in the organization. |
| `get_cluster` | Returns a cluster's details. |
| `get_domain` | Returns a domain's details and configuration. |

#### Alerts, events, and audit logs

| Tool | What it does |
| --- | --- |
| `list_alerts_v2` | Lists alerts across the organization. |
| `list_node_alerts_v2` | Lists alerts for a node. |
| `list_events` | Lists platform events for the organization. |
| `list_node_events` | Lists events for a node. |
| `tail_config_audit` | Reads recent configuration audit entries. |
| `tail_node_audit` | Reads recent audit entries for a node. |
| `list_flow_logs` | Queries recorded network flows with filters and pagination. |

#### Node and cluster VPNs

| Tool | What it does |
| --- | --- |
| `list_node_vpn_networks` | Lists VPN networks configured on a node. |
| `get_node_vpn_network` | Returns the configuration of one VPN network on a node. |
| `list_node_vpn_interfaces` | Lists interfaces in a node VPN network. |
| `list_node_vpn_routes` | Lists routes in a node VPN network. |
| `list_node_vpn_import_routes` | Lists dynamic import routes for a node VPN network. |
| `list_node_vpn_export_routes` | Lists dynamic export routes for a node VPN network. |
| `list_node_vpn_services` | Lists services in a node VPN network. |
| `list_cluster_vpn_networks` | Lists VPN networks configured on a cluster. |
| `get_cluster_vpn_network` | Returns the configuration of one VPN network on a cluster. |
| `get_cluster_vpn_dns` | Returns DNS configuration for a cluster VPN network. |
| `list_cluster_vpn_interfaces` | Lists interfaces in a cluster VPN network. |
| `list_cluster_vpn_routes` | Lists routes in a cluster VPN network. |
| `list_cluster_vpn_import_routes` | Lists dynamic import routes for a cluster VPN network. |
| `list_cluster_vpn_export_routes` | Lists dynamic export routes for a cluster VPN network. |
| `list_cluster_vpn_services` | Lists services in a cluster VPN network. |

#### Virtual networks

| Tool | What it does |
| --- | --- |
| `list_virtual_networks` | Lists virtual networks in the organization. |
| `list_network_routes` | Lists routes in a virtual network. |
| `list_network_objects` | Lists objects in a virtual network. |
| `list_network_groups` | Lists network object groups in a virtual network. |
| `get_network_group` | Lists the members of a network object group. |
| `list_network_port_forwardings` | Lists port forwarding rules in a virtual network. |

### tools (`/mcp/tools`)

This group provides live node diagnostics, utilization history, and debug log tools. It also includes the [historical gateway telemetry tools](#historical-gateway-telemetry). The group requests `nodes::read` and additional OAuth scopes for node diagnostics. Each operation uses the caller's permissions.

#### Node status and utilization

| Tool | What it does |
| --- | --- |
| `get_runtime_status` | Reports running services, disk usage, memory, and systemd unit states from the node. |
| `get_network_status` | Reports the node's current network interfaces, link states, and assigned IP addresses. |
| `get_dataplane_status` | Lists configured gateway routes and reports their current connectivity. |
| `get_errors_status` | Reports current node errors. Set `startupOnly: true` to show only startup errors. |
| `get_node_stats` | Returns recent samples for CPU, memory, disk, heap, traffic, and flow counts. Defaults to a 60-minute window with 5-minute samples and supports windows up to 24 hours. Empty results are inconclusive. If `timedOut` is true, collection stopped at its deadline and the results may be incomplete. |

The former codemode function `getRealtimeUsage` had the lookup alias `get_realtime_usage` in `describe`. Its endpoint returned HTTP 404, so the function was removed. Use `get_node_stats` directly on `/mcp/tools`, or call `codemode.get_node_stats` inside `code`.

#### Network diagnostics

| Tool | What it does |
| --- | --- |
| `list_active_flows` | Lists a node's current network flows. Filter by protocol, IP address, port, container, or virtual network. |
| `test_tcp_connectivity` | Tests whether the node can complete a TCP handshake with a destination and port. |
| `test_repo_connectivity` | Checks reachability for each of the node's configured package repositories. |
| `test_dns_health` | Checks DNS resolution against the node's configured resolvers and reports results for each. |
| `test_gateway_latency` | Runs a latency trace from the node to a gateway and returns per-hop measurements. |
| `test_packet_path` | Simulates a TCP packet entering a virtual network and traces the routing and policy decisions. |
| `get_packet_capture` | Captures traffic on a node interface and returns a bounded set of packet summary lines. Accepts a BPF filter. |
| `ws_ping` | Sends ICMP echo requests from a node and returns latency and packet loss. |
| `ws_arping` | Checks whether a host responds to ARP on the node's local network and reports the responder's MAC address. |

#### Debug logs

| Tool | What it does |
| --- | --- |
| `list_debug_logs` | Lists available debug log archives for a node. |
| `get_debug_log_url` | Returns a signed download URL for a specific debug log archive. |
| `publish_debug_logs` | Asks the node to generate and upload a fresh debug log archive. Check `list_debug_logs` first and reuse a suitable archive if one exists. |

See [Debug Logs]({{<relref "help-center/ops-logs/debug-logs" >}}) for more about these archives.

### Historical gateway telemetry

These tools are available in both the `read` and `tools` groups. They query stored data for windows up to 24 hours and can include per-minute series with `includeSeries: true`.

| Tool | What it does |
| --- | --- |
| `get_hop_monitoring` | Summarizes round-trip time (RTT) for each hop toward a gateway peer. Coverage shows how often a hop answered probes. It does not measure packet loss. |
| `get_gateway_latency_history` | Summarizes tunnel RTT for each gateway and path, including minimum, maximum, mean, and sample count. |

## Combining groups

Combine group names in either order. The server returns the union of their tools. Use the same URL for a given client session.

```text
https://mcp.trustgrid.io/mcp/codemode/read
https://mcp.trustgrid.io/mcp/read/tools
https://mcp.trustgrid.io/mcp/all
```

Use `/mcp/all` or `/mcp/codemode/read/tools` when a client needs all three groups.

## Rate limits

Limits apply per token across all requests:

| Group    | Requests | Window     |
| -------- | -------- | ---------- |
| codemode | 10       | 60 seconds |
| read     | 30       | 60 seconds |
| tools    | 10       | 60 seconds |
| default  | 30       | 60 seconds |

When a limit is exceeded the server returns `429 Too Many Requests` with:

- `Retry-After: <seconds>` — how long to wait before retrying
- `X-RateLimit-Limit: <n>` — the limit for this bucket
- `X-RateLimit-Remaining: 0` — remaining requests in the window
- `X-RateLimit-Reset: <unix timestamp>` — when the window resets

