---
title: Pinning Economics
---

## The Pinning Marketplace

The `hvym-pin-service` Soroban contract on the Stellar blockchain creates a decentralized marketplace for IPFS content redundancy. Publishers pay for their content to be pinned across multiple nodes; pinners earn XLM for hosting that content.

* * *

## How Publishers Create Pin Requests

When a Pintheon node operator wants their content replicated across the network, they create a pin request on-chain:

- **CID** -- the IPFS content identifier for the file
- **Gateway URL** -- where pinners can fetch the content
- **Offer price** -- XLM per pin (in stroops, where 10,000,000 stroops = 1 XLM)
- **Pin quantity** -- how many pinners should host the content (3-10)

The total cost is locked in escrow: `(offer_price x pin_quantity) + platform_fee`. The platform fee is non-refundable; the remaining escrow is refunded if the publisher cancels or the request expires.

* * *

## How Pinners Earn

Each time Pinwheel successfully pins content and calls `collect_pin()` on the contract, the offer price for that pin is transferred directly from escrow to your Stellar wallet.

**Example:** A publisher requests 5 pins at 0.5 XLM each. You claim one pin slot. After fetching, pinning, and verifying the content, you call `collect_pin()` and receive 0.5 XLM (minus a small transaction fee).

* * *

## Pinner Registration

To participate in the pinning marketplace, you must register as a pinner:

- **Join fee** -- a one-time, non-refundable registration fee
- **Stake** -- XLM held by the contract as a good-behavior deposit (refundable when you voluntarily leave)

Your stake is at risk if you're flagged by CID Hunter verification. If enough publishers flag you for not serving claimed content, your stake is forfeited and distributed as bounty to the flaggers.

* * *

## Reputation

The contract tracks your `pins_completed` count -- a transparent, on-chain reputation score. Every successful `collect_pin()` increments this counter. Publishers can inspect pinner reputation when evaluating network health.

* * *

## Slot System

The contract uses a fixed pool of 10 reusable slots. Each slot holds one active pin request. When all pins for a request are claimed, or the request expires, the slot is freed for reuse.

Slots expire automatically after a configurable number of epochs. Expired slots are cleaned up lazily -- anyone can trigger cleanup, and remaining escrow is refunded to the publisher.

* * *

## CID Hunter Bounties

Publishers who run CID Hunter verification on their own Pinwheel daemon can earn bounties by catching dishonest pinners. When a pinner is flagged by enough publishers and hits the flag threshold:

- The pinner is deactivated (can't claim new pins)
- Their staked XLM is divided equally among all flaggers
- Each flagger receives their share as a direct XLM transfer

This creates a self-policing network where honest participation is rewarded and fraud is punished.
