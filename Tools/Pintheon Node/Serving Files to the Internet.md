---
title: Serving Files to the Internet
updated: 2025-09-11 05:27:33Z
created: 2025-09-11 04:54:22Z
latitude: 34.05223420
longitude: -118.24368490
altitude: 0.0000
---

Pintheon nodes allow you to serve files to the internet via tunneling. The recommended approach is to use [Warren](/Tools/Warren/Overview), Heavymeta's native tunneling service, which provides Stellar-authenticated, encrypted tunnels with no third-party dependencies.

> Warren requires a linked Collective Account. See [Getting Started with Warren](/Tools/Warren/Getting Started) for setup.

* * *

## Connect a Pintheon Tunnel

Once your Collective Account is linked and Warren is available, connecting your Pintheon node to the internet is simple:

1. Make sure your Pintheon node is running
2. Navigate to **Pintheon > Tunnel > Connect Pintheon Tunnel**

This automatically creates a Warren tunnel for your node on port 9998. Your node will be assigned a public endpoint URL that anyone on the internet can use to access your hosted files.

You can also connect from the Warren menu directly:

1. Open **Warren > Tunnels > Add Tunnel...**
2. Set **Service Name** to `pintheon`
3. Set **Local Port** to `9998`
4. Enable **Auto-connect** if you want the tunnel to reconnect on startup
5. Click **Connect**

* * *

## Set a Custom Domain

You can map a custom domain to your Pintheon tunnel through Warren:

1. Navigate to **Warren > Custom Domains > Add Domain...**
2. Enter your custom domain
3. Configure a CNAME record with your DNS provider pointing to your node's own address, `<your stellar address>.tunnel.hvym.link`

This domain should also be set as the gateway URL in your running Pintheon node settings.

<img src="/.vitepress/_resources/pintheon_gateway_domain.png" alt="pintheon_gateway_domain.png" width="583" height="354" class="jop-noMdConv">

See [Custom Domains](/Tools/Warren/Custom Domains) for more details on domain configuration.

* * *

## Copy Your Endpoint URL

To share your node's public URL:

- From Pintheon: **Pintheon > Tunnel > Copy Endpoint URL**
- From Warren: **Warren > Copy Endpoint URL**

* * *

## File Serving Example

In this case I uploaded an image to my node.
![pintheon_ipfs_upload.png](/.vitepress/_resources/pintheon_ipfs_upload.png)

The image is now served on the Internet, using the tunnel endpoint.

<img src="/.vitepress/_resources/pintheon_gateway_file.png" alt="pintheon_gateway_file.png" width="687" height="762" class="jop-noMdConv">

* * *
