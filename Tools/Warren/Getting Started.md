---
title: Getting Started with Warren
---

## Prerequisites

Warren requires a **Collective Account** linked in Metavinci. This provides the Stellar wallet used for tunnel authentication and determines your tunnel entitlements based on your membership tier.

> If you don't have a Collective Account yet, visit [heavymeta.art](https://heavymeta.art) to join the Heavymeta Collective.

* * *

## Link Your Collective Account

1. Open Metavinci Desktop
2. Navigate to **Wallet > Link Collective Account**
3. Follow the prompts to connect your Stellar wallet

Once linked, Metavinci queries the Heavymeta roster contract to determine your membership tier. This happens automatically on app startup and whenever you re-link your account.

If you haven't linked a Collective Account, the Warren menu will appear disabled:

```
Warren (link account to enable)    ← greyed out
```

* * *

## The Warren Menu

After linking your Collective Account, the Warren menu appears in the Metavinci system tray between the Pinwheel and Wallet sections. It displays your tier in the menu title:

```
Warren [FORGE]
├── Status: 1/3 tunnels active
├── ─────────────
├── Tunnels
│   ├── pintheon :9998 → [endpoint]  [●]
│   ├── my-api :8080 → [endpoint]    [●]
│   ├── (1 slot available)
│   └── Add Tunnel...
├── ─────────────
├── Custom Domains
│   ├── [domain] ([status])
│   ├── Add Domain...
│   └── Manage Domains...
├── ─────────────
├── Settings
│   ├── Server: tunnel.hvym.link
│   ├── Tier: FORGE (3 tunnels)
│   ├── Refresh Tier
│   ├── Auto-connect on start: [✓]
│   └── Configure...
└── Copy Endpoint URL
```

The status line shows how many of your tier's tunnel slots are currently in use.

* * *

## Your First Tunnel

To open your first tunnel:

1. Click **Warren > Tunnels > Add Tunnel...**
2. In the dialog that opens:
   - **Service Name**: Enter a label (e.g. "pintheon", "my-api")
   - **Local Port**: Enter the port your service is running on (e.g. 9998)
   - **Auto-connect**: Check this if you want the tunnel to reconnect automatically when Metavinci starts
3. Click **Connect**

Warren will authenticate with the tunnel server using your Collective Account wallet and establish the connection. Once connected, you'll receive a public endpoint URL that anyone on the internet can use to reach your local service.

* * *

## Quick Connect from Pintheon

If you're running a Pintheon node, you don't need to manually create a tunnel. Pintheon has a built-in shortcut:

1. Navigate to **Pintheon > Tunnel > Connect Pintheon Tunnel**
2. This automatically creates a Warren tunnel for port 9998

The Pintheon tunnel integrates directly with Warren -- connecting or disconnecting from either menu keeps both in sync.

* * *

## Keyboard Shortcut

Use **Ctrl+Shift+T** to quickly connect all configured tunnels at once.
