---
title: Managing Tunnels
---

## Tunnel List

All your configured tunnels are listed under **Warren > Tunnels**. Each tunnel shows:

- The **service name** and **local port**
- The **public endpoint URL** (when connected)
- A **status indicator**: **●** (green) for active, **○** for disconnected

```
Tunnels
├── pintheon :9998 → https://gabcd.tunnel.hvym.link  [●]
├── my-api :8080 → https://gabcd-1.tunnel.hvym.link  [●]
├── (1 slot available)
├── ─────────────
└── Add Tunnel...
```

* * *

## Adding a Tunnel

Click **Warren > Tunnels > Add Tunnel...** to open the Add Tunnel dialog:

| Field | Description |
|-------|-------------|
| **Service Name** | A unique label for this tunnel (e.g. "pintheon", "jupyter", "my-api") |
| **Local Port** | The localhost port your service listens on (1 -- 65535) |
| **Auto-connect** | Automatically reconnect this tunnel when Metavinci starts |

The dialog also shows your Collective Account address and your current tier with remaining tunnel slots.

### Validation Rules

- Port must be between 1 and 65535
- Port cannot already be used by another tunnel
- Service name must be unique across your tunnels
- Total active tunnels cannot exceed your tier's limit

If you've reached your tier limit, you'll see:

> "Your [TIER] membership allows [N] tunnel(s). Upgrade at heavymeta.link to add more."

* * *

## Connecting and Disconnecting

Each tunnel in the list has its own submenu with actions:

- **Connect** -- establish the tunnel connection
- **Disconnect** -- close the tunnel
- **Copy Endpoint URL** -- copy the public URL to clipboard
- **Remove** -- delete the tunnel configuration

You can also use **Ctrl+Shift+T** to connect all tunnels at once.

* * *

## Multi-Tunnel Support

Warren supports multiple concurrent tunnels, each running as an independent WebSocket connection. This means you can expose several local services simultaneously:

```
Warren [FORGE]
├── pintheon :9998    → https://gabcd.tunnel.hvym.link      [●]
├── jupyter  :8888    → https://gabcd-1.tunnel.hvym.link    [●]
├── my-app   :3000    → https://gabcd-2.tunnel.hvym.link    [●]
```

Each tunnel is identified on the server by a composite key of your Stellar address and service name. If you reconnect a tunnel with the same service name, the old connection is automatically replaced.

* * *

## Auto-Connect

Tunnels marked with **Auto-connect** will automatically reconnect when Metavinci starts. This is useful for services that should always be accessible, like a Pintheon node.

You can toggle auto-connect for individual tunnels when creating or editing them, or enable the global **Auto-connect on start** option in **Warren > Settings**.

* * *

## Notifications

Warren sends desktop notifications when tunnels connect or disconnect, so you always know the status of your exposed services.
