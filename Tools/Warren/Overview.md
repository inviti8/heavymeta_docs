---
title: Warren Tunneling
---

<img src="/.vitepress/_resources/warren_logo.png" alt="warren_logo.png" width="199" height="199" class="jop-noMdConv">

## What is Warren?

Warren is Heavymeta's native tunneling service. It lets you securely expose local services on your machine to the internet through authenticated, encrypted tunnels -- no third-party tunnel providers required.

Warren is powered by the HVYM Tunnler, a WebSocket-based tunneling server with Stellar wallet authentication. Every tunnel connection is verified against your Collective Account on the Heavymeta roster, ensuring only authorized members can open tunnels.

* * *

## Why Warren?

Previously, serving files from a Pintheon node required a third-party service like [Pinggy](https://pinggy.io). While Pinggy still works for basic use, Warren offers significant advantages:

| Feature | Pinggy | Warren |
|---------|--------|--------|
| Authentication | API token | Stellar wallet (Ed25519 JWT) |
| Multi-tunnel | One at a time | Multiple concurrent tunnels |
| Custom domains | Via Pinggy dashboard | Built-in domain management |
| Encryption | TLS only | TLS + optional end-to-end encryption |
| Service flexibility | Pintheon only | Any local service |
| Third-party dependency | Yes | No -- self-hosted by Heavymeta |

* * *

## How It Works

Warren creates a secure WebSocket connection between your machine and the HVYM Tunnler server. When someone visits your tunnel endpoint, the request travels through the server and is forwarded to your local service through the WebSocket connection.

```
Your Machine                    HVYM Tunnler Server              Internet
────────────                    ───────────────────              ────────
localhost:9998  ◄──WebSocket──►  tunnel.hvym.link  ◄──HTTPS──►  Visitors
localhost:8080  ◄──WebSocket──►                    
```

Each tunnel connection is authenticated using a Stellar Ed25519 JWT signed by your Collective Account wallet. The server verifies your identity and checks your membership tier to determine how many tunnels you can open.

* * *

## Tunnel Entitlements by Tier

The number of tunnels you can open depends on your Heavymeta Collective membership tier:

| Tier | Tunnels | Description |
|------|---------|-------------|
| Free | 0 | No tunnel access |
| Spark | 1 | Single tunnel |
| Forge | 3 | Multi-tunnel |
| Founding Forge | 10 | Multi-tunnel |
| Anvil | Unlimited | Unlimited tunnels |

Your tier is stored on-chain in the Heavymeta roster contract and is automatically queried when you link your Collective Account.

* * *

## What Can You Tunnel?

Warren is not limited to Pintheon. You can tunnel any local service running on your machine:

- **Pintheon node** (port 9998) -- serve IPFS-hosted files to the web
- **Web applications** -- expose a local dev server or website
- **APIs** -- share a local API endpoint for testing or collaboration
- **Jupyter notebooks** -- give remote access to a local notebook server
- **Any HTTP service** -- if it listens on a local port, Warren can tunnel it

* * *

## End-to-End Encryption

Warren supports optional zero-knowledge encryption for tunnel traffic. When enabled, the tunnel server routes encrypted data it cannot read -- only you and the connecting client can decrypt the content.

This uses XSalsa20-Poly1305 encryption with keys derived via ECDH from your Stellar keypair, providing:

- **Confidentiality** -- the server cannot read tunnel content
- **Integrity** -- tampering is detected via Poly1305 authentication
- **Forward secrecy** -- a new key is derived for each session
