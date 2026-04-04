It's simple to deploy a gallery to the internet using Andromica and Pintheon. This allows you to focus on creating quality content while your own infrastructure handles the distribution.

* * *

### Prerequisites

1.  [Metavinci](https://heavymeta.art/home/Tools/Pintheon%20Node/Installation.html)
2.  [Andromica](/Tools/Andromica/Installation)
3.  [Link a Collective Account](/Tools/Warren/Getting Started) (required for Warren tunneling)

* * *

### Create a Pintheon Access Token

Andromica needs to communicate with your Pintheon node. To facilitate this, you must create an access token.

<img src="/.vitepress/_resources/cb396314d460a57c0682408f2d510a88.png" alt="cb396314d460a57c0682408f2d510a88.png" width="375" height="243" class="jop-noMdConv">

Open Andromica and navigate to the Settings tab. Copy the key from the '**25519 Pub**' field.

<img src="/.vitepress/_resources/4d142ddd5919dcd4581cef8ddb28a0ef.png" alt="4d142ddd5919dcd4581cef8ddb28a0ef.png" width="365" height="167" class="jop-noMdConv">

In your Pintheon node, press the '**Add Access Token**' button to create a new Access token.

<img src="/.vitepress/_resources/ea1082e39d8fb07fceca4127cbf6a76a.png" alt="ea1082e39d8fb07fceca4127cbf6a76a.png" width="333" height="264" class="jop-noMdConv">

Name the new token, and paste the copied key into the '**Stellar 25519 Public Key**' field, press '**Add**'.

<img src="/.vitepress/_resources/67cd279ef161fb1a357bb48ef0aee759.png" alt="67cd279ef161fb1a357bb48ef0aee759.png" width="312" height="256" class="jop-noMdConv">

A new window will pop up with your Access Token. Press the '**Copy**' button to copy it. <ins>The Access Token only appears when created, and it is not saved</ins>.

<img src="/.vitepress/_resources/16f5275248c28e0029cd80e1f8d73ffd.png" alt="16f5275248c28e0029cd80e1f8d73ffd.png" width="427" height="170" class="jop-noMdConv">

Paste the Access Token into the Andromica Settings, under the Pintheon **Access Token** field.

* * *

### Set the Gateway URL

To expose your Pintheon node to the internet, open a Warren tunnel:

1. Navigate to **Pintheon > Tunnel > Connect Pintheon Tunnel**

Warren will authenticate with your Collective Account and establish a secure tunnel to your node on port 9998. Once connected, copy the public endpoint URL from **Pintheon > Tunnel > Copy Endpoint URL** or **Warren > Copy Endpoint URL**.

Paste the Warren endpoint URL into the Andromica Settings, under the Pintheon **Node URL** field. <ins>Make sure there are no extra spaces or characters pasted into the field.</ins>

* * *

### Deploy the Gallery

1. In Andromica, import your images and apply any desired protection (watermarks, aposematic scrambling, or encryption)
2. Select a gallery template and customize the styling
3. Deploy to your Pintheon node

Andromica will upload all media files to your Pintheon node via IPFS, then generate the gallery using the deployed media links.

Once deployment completes, your gallery is live at your Warren endpoint URL.

<img src="/.vitepress/_resources/60bea2da8bb5b09cfd315609e45be0ee.png" alt="60bea2da8bb5b09cfd315609e45be0ee.png" width="483" height="293" class="jop-noMdConv">

If you look in your Pintheon node, you'll find that all the media files and the gallery are shown as uploaded.

It's that easy to deploy and self-host a fully functional gallery from your own hardware.

For custom domain setup, see [Warren Custom Domains](/Tools/Warren/Custom Domains).
