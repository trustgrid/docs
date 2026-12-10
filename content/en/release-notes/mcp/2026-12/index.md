---
title: December 2026 MCP Server Release Notes
linkTitle: December 2026
type: docs
date: 2026-12-04
description: "December 2026 MCP Server Release Notes"
---

## December 10, 2026 - Minor Release

### OAuth Token Refresh

Fixed an issue that could require MCP clients using HTTP Basic authentication to sign in again when their access token expired. These clients can now refresh their access tokens and stay connected.

## December 4, 2026 - Minor Release

### Node Utilization History

Use `get_node_stats` to see how a node's CPU, memory, disk usage, and network traffic change over time. By default, the tool returns samples at five-minute intervals over the last hour. You can request up to 24 hours. An empty result or a timeout does not mean the node has no stats.

The new tool replaces `get_realtime_usage`, which returned HTTP 404. See [Available Tools]({{<relref "docs/mcp/tools" >}}).
