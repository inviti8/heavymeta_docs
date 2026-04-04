---
title: Getting Started with Pinwheel
---

## Prerequisites

Before starting Pinwheel, ensure:

1. **Pintheon is running** -- Pinwheel needs the Kubo IPFS node inside your Pintheon container
2. **A Stellar wallet is available** in Metavinci on the current network (testnet or mainnet)
3. **`hvym-pinwheel` is installed** -- if not, Metavinci will show an error on first launch

* * *

## Starting Pinwheel

1. Open the **Pinwheel** menu in the Metavinci system tray
2. Click **Start Pinwheel**

Metavinci will validate that Pintheon is active and a wallet is configured, then launch the daemon in the background. The status indicator will change to **Running**.

> On first run, you may be prompted to select a wallet and register as a pinner on the `hvym-pin-service` contract.

* * *

## The Pinwheel Menu

```
Pinwheel
├── Status: Running              ← green when active
├── ─────────────
├── Start Pinwheel
├── Stop Pinwheel
├── ─────────────
├── Mode: auto                   ← toggle between auto and approve
├── Settings
│   ├── Select Wallet...
│   └── Set Min Price...
└── Dashboard
    ├── Earnings: 3.50 XLM (7 claims)
    ├── Pins: 15
    ├── Offers: 42
    └── Approve All Pending      ← only in approve mode
```

* * *

## Configuration

### Select Wallet

Navigate to **Pinwheel > Settings > Select Wallet...** to choose which Stellar wallet Pinwheel uses for signing transactions and receiving payments.

### Set Minimum Price

Navigate to **Pinwheel > Settings > Set Min Price...** to set the minimum XLM you'll accept per pin. Offers below this threshold are ignored. The default is 1 XLM.

### Mode Toggle

Click **Mode** to switch between **auto** (pins immediately) and **approve** (queues for review). You can switch modes at any time without restarting the daemon.

* * *

## Dashboard

When Pinwheel is running, the **Dashboard** submenu shows live statistics updated every 30 seconds:

| Stat | Description |
|------|-------------|
| **Earnings** | Total XLM earned and number of successful claims |
| **Pins** | Number of CIDs currently pinned on your node |
| **Offers** | Total pinning offers seen since startup |

In approve mode, **Approve All Pending** accepts all queued offers at once.

When you receive a payment, Pinwheel shows a desktop notification with the amount earned.

* * *

## Stopping Pinwheel

Click **Stop Pinwheel** in the tray menu. The daemon will gracefully shut down, completing any in-progress pin operations before stopping.
