---
title: Pinwheel
---

<img src="/.vitepress/_resources/pinwheel_logo.png" alt="pinwheel_logo.png" width="164" height="164" class="jop-noMdConv">

## What is Pinwheel?

Pinwheel is an IPFS pinning daemon that lets you earn XLM by pinning content for other Pintheon node operators on the network.

When a Pintheon publisher wants their content to be more resilient -- available from multiple locations, not just their own node -- they create a pinning request on the `hvym-pin-service` Soroban smart contract. Pinwheel listens for these requests and automatically downloads, pins, and serves the content from your node, collecting payment in XLM.

* * *

## How It Works

1. A **publisher** creates a pin request on-chain, specifying the content CID, their gateway URL, the number of pins they want, and the price per pin. XLM is locked in escrow.
2. **Pinwheel** detects the request via Soroban events, evaluates it against your configured minimum price, and decides whether to accept.
3. If accepted, Pinwheel **fetches the content** from the publisher's gateway, **adds it to your local IPFS node**, and **verifies** the CID matches.
4. Pinwheel calls `collect_pin()` on the contract, and the **escrowed XLM is transferred** directly to your wallet.

```
Publisher                         Contract                         Your Pinwheel
────────                         ────────                         ─────────────
create_pin(cid, price, qty)  ──►  Lock escrow
                                  Emit PIN event  ──────────────►  Detect event
                                                                   Filter by min_price
                                                                   Fetch from gateway
                                                                   Pin to local IPFS
                                                  ◄──────────────  collect_pin(slot_id)
                                  Transfer XLM to pinner  ──────►  Earned ✓
```

* * *

## Operating Modes

Pinwheel supports two modes, switchable at runtime from the tray menu:

### Auto Mode
Pinwheel automatically pins and claims payment for any offer that meets your minimum price threshold. Set it and forget it.

### Approve Mode
Offers that pass your filter are queued for your review. You can inspect each offer and approve or reject it before Pinwheel pins the content. Use **Approve All Pending** in the dashboard to accept the entire queue at once.

* * *

## CID Hunter

Pinwheel includes an optional verification system called **CID Hunter**. When enabled, it monitors whether other pinners who claimed your published content are actually serving it on the IPFS network.

CID Hunter verifies pinners using standard IPFS Bitswap protocol -- connecting directly to the pinner's node and requesting the content blocks. If a pinner repeatedly fails verification, CID Hunter submits a flag to the contract. When enough publishers flag the same pinner, the pinner's stake is forfeited and distributed as a bounty to the flaggers.

This keeps the network honest: pinners who claim payment without actually serving the content get caught and penalized.

* * *

## Requirements

- **Pintheon must be running** -- Pinwheel uses the Kubo IPFS node inside your Pintheon container
- **A Stellar wallet** configured in Metavinci on the active network
- **`hvym-pinwheel` package** installed (`pip install hvym-pinwheel`)
