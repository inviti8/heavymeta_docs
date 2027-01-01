---
title: Custom Domains
---

## Overview

By default, Warren assigns a tunnel endpoint URL based on your Stellar address (e.g. `https://gabcd.tunnel.hvym.link`). You can map a custom domain to your tunnel for a more memorable and professional URL.

* * *

## Adding a Custom Domain

1. Navigate to **Warren > Custom Domains > Add Domain...**
2. Enter the domain you want to use (e.g. `mysite.example.com`)
3. Follow the DNS configuration instructions provided

You'll need to create a DNS record pointing your domain to the Warren tunnel server. The exact record type and value will be shown in the setup dialog.

* * *

## Managing Domains

Use **Warren > Custom Domains > Manage Domains...** to view and manage all your configured custom domains. Each domain shows its current status:

- **Active** -- domain is properly configured and resolving
- **Pending** -- DNS changes haven't propagated yet
- **Error** -- DNS configuration issue detected

* * *

## DNS Configuration

To point your custom domain to your Warren tunnel, create a CNAME record with your DNS provider:

| Record Type | Name | Value |
|-------------|------|-------|
| CNAME | `mysite.example.com` | `<your stellar address>.tunnel.hvym.link` |

DNS propagation can take up to 48 hours, though it typically completes within a few minutes to a few hours.
