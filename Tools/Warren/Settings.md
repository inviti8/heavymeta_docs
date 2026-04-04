---
title: Warren Settings
---

## Accessing Settings

Navigate to **Warren > Settings** to view and configure your tunnel settings.

* * *

## Settings Overview

| Setting | Description |
|---------|-------------|
| **Server** | The HVYM Tunnler server URL (default: `tunnel.hvym.link`) |
| **Tier** | Your current Collective membership tier and tunnel allowance (read-only) |
| **Refresh Tier** | Re-query the roster contract to update your cached tier |
| **Auto-connect on start** | Automatically connect all auto-connect tunnels when Metavinci launches |
| **Configure...** | Opens the full Warren settings dialog |

* * *

## Tier Information

Your tier is read from the Heavymeta roster contract on the Stellar blockchain. It determines how many tunnels you can open simultaneously:

| Tier | Tunnels |
|------|---------|
| Free | 0 |
| Spark | 1 |
| Forge | 3 |
| Founding Forge | 10 |
| Anvil | Unlimited |

The tier is cached locally so it doesn't need to be queried on every menu render. It refreshes automatically on:

- App startup (in the background)
- Collective Account link or re-link
- Manual **Refresh Tier** action

If you've recently upgraded your membership, click **Refresh Tier** to pull the latest entitlements.

* * *

## Server Configuration

The default tunnel server is `tunnel.hvym.link`. This can be changed in the settings dialog if you're connecting to a different HVYM Tunnler instance (e.g. for development or testing).
