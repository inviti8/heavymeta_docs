---
title: Run Andromica
---

#### Running Andromica

Launch Andromica from your applications menu or by running the executable directly.

* * *

### Application Modes

Andromica operates in two modes, toggled from the main interface:

- **Image Mode** (butterfly icon) -- For creating and protecting your galleries
- **Browser Mode** (globe icon) -- For subscribing to and viewing other creators' protected content

* * *

### First Run Setup

On first launch:

1. Andromica will generate a Stellar keypair for you. This keypair is used for encryption, authentication, and subscriber management.
2. Configure your **Pintheon node connection** in Settings if you plan to deploy galleries (enter your node URL and access token).
3. Configure **IPFS settings** if you're running a local IPFS node.

* * *

### Creating a Gallery

1. Switch to **Image Mode**
2. Import your images using the import button
3. Apply protection:
   - **Watermarks** -- Add visible watermarks with custom positioning
   - **IPTC Metadata** -- Embed copyright and ownership information
   - **Protection Mode** -- Choose between Aposematic (visual scrambling) or Encrypted (full cipher)
4. Select a **gallery template** (Default, Album, Showcase, Publication, or Theater)
5. Customize the gallery title, description, and theme colors
6. Deploy to your Pintheon node

* * *

### Subscribing to Content

1. Switch to **Browser Mode**
2. Add a subscription by entering a creator's Pintheon node address
3. Andromica will use your Stellar keypair to establish an encrypted channel with the creator
4. Protected content is decrypted locally -- only you can view it

* * *

### Managing Subscribers

As a creator, you can manage who has access to your content:

1. Navigate to subscriber management in Settings
2. Add subscribers by their Stellar public key
3. Each subscriber receives a unique encrypted copy of your content via ECDH key exchange
