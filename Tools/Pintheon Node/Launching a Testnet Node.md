---
title: Launching a Testnet Node
updated: 2025-09-10 00:06:34Z
created: 2025-07-27 20:06:33Z
latitude: 35.70902590
longitude: 139.73199250
altitude: 0.0000
---

&nbsp;

## Video Walkthrough
<iframe width="560" height="315" src="/.vitepress/_resources/LaunchPintheon.mp4" frameborder="0" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>




## Open Pintheon

Once the Pintheon container is up and running, it will be accessible at: https://local.pintheon.com:9999/admin

SSL certificates are automatically generated and installed into your system trust store by Metavinci during Pintheon setup (using mkcert). The local domain `local.pintheon.com` is also added to your hosts file automatically. No manual certificate or browser configuration is needed.

> If the hosts file update fails (rare), Metavinci will prompt you to manually add `127.0.0.1 local.pintheon.com` to your system hosts file.

* * *

## Launch UI

<img src="/.vitepress/_resources/pintheon_launch_page_1.png" alt="pintheon_launch_page_1.png" width="539" height="320" class="jop-noMdConv">

In order to launch your node, you must have a launch key and token. These are generated on the (Heavymeta Portal)[https://heavymeta.art]

* * *

## Launch Token Generator

<img src="/.vitepress/_resources/enable_stellar.png" alt="enable_stellar.png" width="549" height="278" class="jop-noMdConv">

When logged into the Heavymeta Portal, navigate to the /launch page.  Stellar Network must be enabled to generate Pintheon credentials.

<img src="/.vitepress/_resources/pintheon_token_gen1.png" alt="pintheon_token_gen1.png" width="549" height="278" class="jop-noMdConv">

With Stellar Network enabled, you'll now be able to generate the Launch token and Launch key.  Copy the generated to ken from the portal into the launch token field for your Pintheon node.

* * *

## Copy Launch Key from email

<img src="/.vitepress/_resources/Screenshot%202025-08-04%20180653.png" alt="Screenshot 2025-08-04 180653.png" width="544" height="512" class="jop-noMdConv">

Your launch key will be sent to the provided email address. Along with the address of your node on the Stellar network. The node is pre-funded with xlm to cover the launch fees.  You'll need to keep this address funded to perform additional network actions.

* * *

## Paste Launch token and key

<img src="/.vitepress/_resources/pintheon_launch_page_2.png" alt="pintheon_launch_page_2.png" width="546" height="540" class="jop-noMdConv">

Paste both the launch token and key into their related fields, and click the 'Establish' button.

* * *

## Establish Node on Network

<img src="/.vitepress/_resources/establish_pintheon_node.png" alt="establish_pintheon_node.png" width="543" height="521" class="jop-noMdConv">

Enter a unique name for your node, a description, and some optional meta data.  Then click the 'Save Keystore' button, to establish your node data on the Stellar Network.

* * *

## Save Node Keystore

<img src="/.vitepress/_resources/creat_keystore_1.png" alt="creat_keystore_1.png" width="547" height="512" class="jop-noMdConv">

You will be prompted to enter a password.  This will create an encrypted keystore file.  **DO NOT lose your password, or the file,** it is required to enter the dashboard of your node.

* * *

## Load Keystore to login to Node

<img src="/.vitepress/_resources/authenticate.png" alt="authenticate.png" width="548" height="428" class="jop-noMdConv">

After the encrypted keystore is generated and downloaded, you'll be redirected to the 'Authenticate' page.  From here you can click the 'Authenticate' button, enter your password, and select you encrypted keystore file.  Which will log you into the dashboard.

&nbsp;