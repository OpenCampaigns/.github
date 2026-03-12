# OpenCampaigns Documentation

**Version:** 1.0  

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [For Merchants](#for-merchants)
3. [For Publishers](#for-publishers)
4. [For Users](#for-users)
5. [For Developers (SDK)](#for-developers-sdk)

---

## Getting Started

OpenCampaigns has three types of participants. Choose your path:

| I am a... | I want to... | Start here |
|---|---|---|
| **Merchant** | Publish my products as campaigns | [For Merchants](#for-merchants) |
| **Publisher** | Display ads on my website | [For Publishers](#for-publishers) |
| **User** | Control what ads I see | [For Users](#for-users) |
| **Developer** | Build a custom integration | [For Developers](#for-developers-sdk) |

---

## For Merchants

Merchants publish campaigns to the decentralized network. Campaigns are cryptographically signed with your private key and broadcast to Nostr relays.

### Option A — Shopify App

1. Install the OpenCampaigns Shopify App from your Shopify admin panel.
2. The app automatically creates `/.well-known/opencampaigns.json` via a Shopify App Proxy.
3. Enable products or discounts for syndication — the app listens to `products/update` and `discounts/create` webhooks and broadcasts signed Nostr events automatically.
4. Your campaigns are live on the network.

### Option B — WooCommerce Plugin

1. Install the OpenCampaigns plugin in your WordPress dashboard.
2. The plugin hooks into product and coupon save actions.
3. Enable the "Publish to OpenCampaigns" option on any product or discount.
4. The plugin generates your key pair on first run and stores the private key in WordPress secrets.

### Option C — Magento Module

1. Install the OpenCampaigns Magento module via Composer.
2. Configure your Nostr relay list and keypair in the module settings.
3. Products enabled for syndication are automatically broadcast on save.

### Option D — Manual / Custom

Host a JSON file at `https://yourdomain.com/.well-known/opencampaigns.json` following the [Protocol Specification](./PROTOCOL.md#the-campaign-manifest).

Generate a keypair and sign your campaigns using the SDK:

```bash
npm install @opencampaigns/sdk
```

```typescript
import { generatePrivateKey, getPubKeyFromSecret, signCampaigns } from '@opencampaigns/sdk';

const privateKey = generatePrivateKey();
const pubkey = getPubKeyFromSecret(privateKey);

const campaigns = [
  {
    id: 'camp_001',
    type: 'offer',
    title: 'My Product – 10% Off',
    url: 'https://yourdomain.com/products/my-product',
    image: 'https://cdn.yourdomain.com/banner.webp',
    image_fallback: 'ipfs://QmYourCID...',
    tags: ['your', 'category', 'tags'],
    tracking: {
      engine: 'utm',
      parameters: [
        { key: 'utm_source', value: 'opencampaigns' },
        { key: 'utm_medium', value: 'display' }
      ]
    }
  }
];

const signature = signCampaigns(campaigns, privateKey);

const manifest = {
  version: '1.0',
  publisher: { name: 'Your Store', website: 'https://yourdomain.com', pubkey },
  campaigns,
  signature
};

// Write `manifest` to /.well-known/opencampaigns.json on your server
```

Then publish to Nostr relays:

```typescript
import { NostrRelayClient } from '@opencampaigns/sdk';

const client = new NostrRelayClient([
  'wss://relay.damus.io',
  'wss://nostr.wine'
]);

await client.publishEvent(signedNostrEvent);
```

---

## For Publishers

Publishers embed the `<open-campaign>` Web Component on their site. No backend, API keys, or account required.

### Installation

**Via CDN (recommended):**

```html
<script type="module"
  src="https://cdn.jsdelivr.net/npm/@opencampaigns/display/dist/open-campaign.js">
</script>
```

**Via npm:**

```bash
npm install @opencampaigns/display
```

```typescript
import '@opencampaigns/display';
```

### Embedding an Ad Slot

Place the `<open-campaign>` element anywhere on your page:

```html
<!-- Show ads matching these intent tags -->
<open-campaign tags="home office, ergonomic chairs"></open-campaign>
```

The component will:
1. Subscribe to Nostr relays for Kind 30078 campaign events matching your `tags`.
2. Verify each campaign's Schnorr signature before displaying it.
3. Render the banner using `<image-fallback>` — CDN first, IPFS on failure.
4. Append tracking parameters to all click-through URLs.

### Tips for Publishers

- **Choose specific tags** that match your audience for higher relevance and better conversion rates.
- **Multiple slots** can be embedded with different `tags` values on the same page.
- Ad display is **entirely client-side** — the component does not call any OpenCampaigns server.

---

## For Users

### Install the Browser Extension

1. Visit the [Chrome Web Store](https://github.com/OpenCampaigns/chrome-extension) (link to be updated on public release).
2. Click **Add to Chrome**.
3. Open the extension popup.

### Declare Your Interests

In the extension settings, add topics you're interested in:

```
✅ home office
✅ software tools
✅ fitness equipment
```

Block categories you don't want to see:

```
🚫 gambling
🚫 nsfw
```

### How It Works

- The extension subscribes to Nostr relays for campaigns matching your declared interests.
- It **verifies every campaign's cryptographic signature** before it is shown to you.
- Campaigns are injected into `<open-campaign>` slots on websites you visit.
- **No data about you or your interests is ever sent to a remote server.** All matching happens locally in your browser.

---

## For Developers (SDK)

The `@opencampaigns/sdk` TypeScript package is the core library. It works in both browser and Node.js environments.

### Installation

```bash
npm install @opencampaigns/sdk
```

### Module Overview

```typescript
import {
  // Cryptography
  generatePrivateKey,
  getPubKeyFromSecret,
  signCampaigns,
  verifyCampaignsSignature,

  // Nostr relay client
  NostrRelayClient,

  // Identity: fetch & verify /.well-known/opencampaigns.json
  fetchAndValidateIdentity,

  // Asset resolution (ipfs:// → https://)
  resolveAssetUri,
  validateMediaConstraints,

  // Conversion tracking: build UTM/affiliate URLs
  constructTrackingUrl,

  // IPFS bridge (stub — requires provider)
  pushToIPFS,
  pullFromIPFS,
} from '@opencampaigns/sdk';
```

### Common Patterns

**Verify a merchant's manifest before consuming their campaigns:**

```typescript
const schema = await fetchAndValidateIdentity('acme.com');
// Throws if signature is invalid or manifest is malformed
console.log(schema.campaigns);
```

**Resolve an IPFS image URI for display:**

```typescript
const httpUrl = resolveAssetUri('ipfs://QmXf7k9bLmNpR3uW...');
// → 'https://ipfs.io/ipfs/QmXf7k9bLmNpR3uW...'
```

**Build a click-through URL with tracking parameters:**

```typescript
const url = constructTrackingUrl(campaign);
// → 'https://acme.com/products/ergomax-pro?utm_source=opencampaigns&...'
```

**Subscribe to live campaigns from Nostr relays:**

```typescript
const client = new NostrRelayClient(['wss://relay.damus.io', 'wss://nostr.wine']);

const sub = client.subscribeToCampaigns((event) => {
  console.log('New campaign event:', event);
}, 'acme.com'); // optional domain filter

// Later: clean up
client.close();
```

### IPFS Integration

`pushToIPFS` and `pullFromIPFS` are currently stubs pending integration with a pinning provider (e.g., [Helia](https://github.com/ipfs/helia) or [Pinata](https://www.pinata.cloud/)). To implement:

```typescript
// Example: integrate with Pinata
async function pushToIPFS(data: OpenCampaignsSchema): Promise<string> {
  const res = await fetch('https://api.pinata.cloud/pinning/pinJSONToIPFS', {
    method: 'POST',
    headers: { Authorization: `Bearer ${PINATA_JWT}`, 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
  });
  const { IpfsHash } = await res.json();
  return IpfsHash; // CID
}
```

### Full Protocol Reference

For event schemas, Nostr event kinds, cryptographic details, and security considerations, see [PROTOCOL.md](./PROTOCOL.md).

---

*OpenCampaigns is open source — [github.com/OpenCampaigns](https://github.com/OpenCampaigns)*
