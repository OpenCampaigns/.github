# OpenCampaigns Protocol Specification

**Version:** 1.0  
**Status:** Draft  
**Last Updated:** 2026-03-12

---

## Table of Contents

1. [Overview](#overview)
2. [Core Concepts](#core-concepts)
3. [The Campaign Manifest (`opencampaigns.json`)](#the-campaign-manifest)
4. [Cryptography](#cryptography)
5. [Nostr Event Distribution](#nostr-event-distribution)
6. [Asset Resolution (IPFS + CDN Hybrid)](#asset-resolution)
7. [Conversion Tracking](#conversion-tracking)
8. [Identity Validation](#identity-validation)
9. [Publisher Web Component](#publisher-web-component)
10. [SDK Reference](#sdk-reference)
11. [Security Considerations](#security-considerations)

---

## Overview

OpenCampaigns is a decentralized, open-source advertising protocol. It removes centralized ad exchanges from the equation by establishing a direct, cryptographically-verified communication channel between **merchants** (campaign creators), **Nostr relays** (distribution infrastructure), and **publishers** (websites embedding ad slots).

Key protocol guarantees:
- Every campaign is **cryptographically signed** by the merchant. No relay, publisher, or intermediary can alter it.
- Campaign discovery is **intent-driven**: users explicitly declare their interests. No behavioral profiling.
- Creative assets are **censorship-resistant**: served from CDNs with automatic IPFS fallback.
- The protocol is **open**: any party can run a relay, build an integration, or verify a campaign.

---

## Core Concepts

| Role | Description |
|---|---|
| **Merchant** | Creates and signs campaigns. Hosts `/.well-known/opencampaigns.json`. |
| **Relay** | A Nostr relay that stores and forwards campaign events (Kind 30078). |
| **Publisher** | A website embedding the `<open-campaign>` Web Component to display ads. |
| **User** | A browser user with the OpenCampaigns extension installed, declaring explicit interest tags. |
| **Extension** | The Chrome Extension that intercepts Nostr events, validates signatures, and injects matched campaigns into publisher slots. |

---

## The Campaign Manifest

Every merchant self-hosts a JSON file at a well-known URL path. This file is the canonical, tamper-evident source of truth for their campaigns.

**URL:** `https://<merchant-domain>/.well-known/opencampaigns.json`

### Schema

```typescript
interface OpenCampaignsSchema {
  version: string;           // Protocol version, currently "1.0"
  publisher: Publisher;      // Merchant identity
  campaigns: Campaign[];     // Active campaigns
  signature?: string;        // Schnorr signature over the campaigns array
}

interface Publisher {
  name: string;              // Merchant display name
  website: string;           // Merchant canonical website
  pubkey: string;            // Hex-encoded secp256k1 public key (Nostr format)
}

interface Campaign {
  id: string;                // Unique campaign identifier
  type: 'offer' | 'affiliate';
  title: string;             // Ad headline
  description?: string;      // Optional ad copy
  url: string;               // Click destination URL
  image?: string;            // Primary image URI (https://, ipfs://, or raw CID)
  image_fallback?: string;   // Secondary image URI (IPFS) if primary fails
  assets?: Asset[];          // Additional creative assets
  tags: string[];            // Intent tags for matching (e.g. ["home office", "ergonomic"])
  expires?: string;          // ISO 8601 expiry datetime (optional)
  tracking?: TrackingSettings;
}

interface Asset {
  type: string;              // MIME type or asset role (e.g. "banner", "image/webp")
  url: string;               // Asset URI (https:// or ipfs://)
}

interface TrackingSettings {
  engine: string;            // Tracking engine identifier (e.g. "utm", "mercadolivre")
  parameters: TrackingParameter[];
}

interface TrackingParameter {
  key: string;               // Query parameter name (e.g. "utm_source")
  value: string;             // Query parameter value (e.g. "opencampaigns")
}
```

### Example

```json
{
  "version": "1.0",
  "publisher": {
    "name": "Acme Corp",
    "website": "https://acme.com",
    "pubkey": "3bf0c63fcb93463407af97a5e5ee64fa883d107ef9e558472c4eb9aaaeffa"
  },
  "campaigns": [
    {
      "id": "camp_erg_001",
      "type": "offer",
      "title": "ErgoMax Pro Chair – 20% Off",
      "description": "Best-in-class lumbar support for the modern home office.",
      "url": "https://acme.com/products/ergomax-pro",
      "image": "https://cdn.acme.com/imgs/ergomax-banner.webp",
      "image_fallback": "ipfs://QmXf7k9bLmNpR3uW...",
      "tags": ["home office", "ergonomic", "furniture"],
      "expires": "2026-06-01T00:00:00Z",
      "tracking": {
        "engine": "utm",
        "parameters": [
          { "key": "utm_source", "value": "opencampaigns" },
          { "key": "utm_medium", "value": "display" },
          { "key": "utm_campaign", "value": "camp_erg_001" }
        ]
      }
    }
  ],
  "signature": "a1b2c3d4e5f6..."
}
```

---

## Cryptography

OpenCampaigns uses **Schnorr signatures over the secp256k1 elliptic curve** — the same primitive securing the Bitcoin network — via the `nostr-tools` library.

### Key Generation

```typescript
import { generatePrivateKey, getPubKeyFromSecret } from '@opencampaigns/sdk';

const privateKey = generatePrivateKey();       // Uint8Array (32 bytes)
const publicKey  = getPubKeyFromSecret(privateKey); // Hex-encoded string
```

> **Important:** The private key must be stored securely offline (e.g., environment variable or secrets manager). It is never transmitted or included in the manifest.

### Signing the Manifest

The signature is computed over the `campaigns` array. The process wraps the JSON-serialized campaigns in a deterministic Nostr event envelope of **Kind 27333** with `created_at: 0` to produce a stable, reproducible message hash.

```typescript
import { signCampaigns } from '@opencampaigns/sdk';

const signature = signCampaigns(campaigns, privateKey);
// → 64-byte hex Schnorr signature
```

Internally, the signing process:
1. Serializes `campaigns` to a deterministic JSON string.
2. Wraps it in a Nostr event template: `{ kind: 27333, created_at: 0, tags: [], content: JSON.stringify(campaigns) }`.
3. Computes the event hash (`SHA-256` of the canonical serialization).
4. Produces a Schnorr signature over that hash.

### Verifying a Signature

```typescript
import { verifyCampaignsSignature } from '@opencampaigns/sdk';

const isValid = verifyCampaignsSignature(campaigns, signature, publisher.pubkey);
// → boolean
```

Any client (browser extension, relay, or third-party auditor) can independently verify any manifest without trusting an intermediary.

---

## Nostr Event Distribution

Campaigns are broadcast as **Nostr events** to enable real-time, decentralized discovery. Any Nostr relay becomes a campaign relay.

### Event Kind

| Parameter | Value |
|---|---|
| **Kind** | `30078` (parameterized replaceable event) |
| **Tag `#t`** | `opencampaigns` (required, for relay-side filtering) |
| **Tag `#d`** | merchant domain (optional, enables domain-scoped subscriptions) |
| **`limit`** | `100` per subscription by default |

> **Note:** The Nostr relay subscription uses Kind **30078**. The local manifest signature uses Kind **27333** as an internal envelope for deterministic hashing only — it is not published to relays.

### Publishing a Campaign Event

```typescript
import { NostrRelayClient } from '@opencampaigns/sdk';

const client = new NostrRelayClient([
  'wss://relay.damus.io',
  'wss://nostr.wine',
  'wss://relay.snort.social'
]);

await client.publishEvent(signedNostrEvent);
```

### Subscribing to Campaigns

```typescript
// Subscribe to all OpenCampaigns events
client.subscribeToCampaigns((event) => {
  // Validate signature before using
  console.log(event);
});

// Subscribe filtered by a specific merchant domain
client.subscribeToCampaigns((event) => {
  console.log(event);
}, 'acme.com');
```

The `NostrRelayClient` uses `nostr-tools/pool` (`SimplePool`) under the hood, automatically verifying event signatures on ingestion via `pool.verifyEvent = verifyEvent`.

### Relay Selection

Any Nostr-compatible relay (`wss://`) can be used. For improved campaign indexing and performance, relays supporting NIP-12 (Generic Tag Queries) are recommended, as OpenCampaigns relies on `#t` and `#d` tag filters.

---

## Asset Resolution

Ad creatives use a **hybrid URI strategy** to balance speed and censorship-resistance.

### URI Formats Supported

| Format | Example | Behaviour |
|---|---|---|
| `https://` | `https://cdn.acme.com/banner.webp` | Served directly |
| `ipfs://` | `ipfs://QmXf7k...` | Resolved via configured IPFS gateway |
| Raw CID | `QmXf7k...` or `bafy...` | Resolved via configured IPFS gateway |

### Resolution Logic (`resolveAssetUri`)

```typescript
import { resolveAssetUri } from '@opencampaigns/sdk';

resolveAssetUri('ipfs://QmXf7k9bLmNpR3uW...');
// → 'https://ipfs.io/ipfs/QmXf7k9bLmNpR3uW...'
```

**Default IPFS gateways** (in priority order):
1. `https://ipfs.io/ipfs/`
2. `https://cloudflare-ipfs.com/ipfs/`
3. `https://gateway.pinata.cloud/ipfs/`

A custom gateway list can be provided via `ResolveOptions`.

### The `<image-fallback>` Component

The `@opencampaigns/display` package includes an `<image-fallback>` Web Component that:
1. Attempts to load the primary `image` URL (typically a fast CDN endpoint).
2. If the CDN fails (404, network error, censorship), transparently falls back to the `image_fallback` IPFS URI.
3. This ensures ad creatives remain permanently visible even if the CDN is taken down.

### Media Validation

Before publishing, images should be validated:

```typescript
import { validateMediaConstraints } from '@opencampaigns/sdk';

const isValid = await validateMediaConstraints(imageUrl, 5 * 1024 * 1024); // 5MB max
```

This performs an HTTP `HEAD` request to check `Content-Length` before the full asset is pinned to IPFS.

---

## Conversion Tracking

OpenCampaigns uses a URL parameter-based tracking system, compatible with standard analytics platforms (UTM, affiliate networks, etc.).

### Building a Tracking URL

```typescript
import { constructTrackingUrl } from '@opencampaigns/sdk';

const campaign = {
  url: 'https://acme.com/products/ergomax-pro',
  tracking: {
    engine: 'utm',
    parameters: [
      { key: 'utm_source', value: 'opencampaigns' },
      { key: 'utm_medium', value: 'display' },
      { key: 'utm_campaign', value: 'camp_erg_001' }
    ]
  },
  // ...other fields
};

constructTrackingUrl(campaign);
// → 'https://acme.com/products/ergomax-pro?utm_source=opencampaigns&utm_medium=display&utm_campaign=camp_erg_001'
```

Parameters are merged into the base `url` using the standard `URLSearchParams` API, preserving any pre-existing query parameters.

### Web-of-Trust Scoring

Verified conversions yield **signed action proofs** that contribute to a participant's Web-of-Trust score on the relay network:
- **Publishers** with high conversion rates and low fraud surface higher in relay ranking algorithms.
- **Merchants** with signed proof of delivery earn greater trust from the relay community.
- Malicious actors (click fraud, ad injection) are statistically filtered out through decentralized community scoring — no central authority required.

---

## Identity Validation

Any party can independently validate a merchant's identity by fetching and verifying their manifest.

```typescript
import { fetchAndValidateIdentity } from '@opencampaigns/sdk';

const schema = await fetchAndValidateIdentity('acme.com');
// Fetches https://acme.com/.well-known/opencampaigns.json
// Verifies the Schnorr signature against publisher.pubkey
// Throws if the signature is invalid or the manifest is malformed
```

The validation process:
1. Fetches `https://<domain>/.well-known/opencampaigns.json` over HTTPS.
2. Checks that `publisher.pubkey` is present.
3. Checks that `signature` is present.
4. Calls `verifyCampaignsSignature(campaigns, signature, pubkey)`.
5. Returns the validated `OpenCampaignsSchema` or throws a descriptive error.

---

## Publisher Web Component

Publishers embed campaigns using the `@opencampaigns/display` package — a set of Lit-based Web Components requiring zero backend infrastructure.

### Installation

```html
<script type="module"
  src="https://cdn.jsdelivr.net/npm/@opencampaigns/display/dist/open-campaign.js">
</script>
```

### Usage

```html
<!-- Displays campaigns matching all declared tags -->
<open-campaign tags="home office, ergonomic chairs"></open-campaign>
```

The `<open-campaign>` component:
1. Parses the `tags` attribute into an array of intent strings.
2. Connects to configured Nostr relays and subscribes to Kind 30078 events.
3. For each received event, validates the Schnorr signature via `@opencampaigns/sdk`.
4. Renders verified campaign banners using the `<image-fallback>` component for resilient asset delivery.
5. Applies conversion tracking parameters to all click-through URLs.

All processing is entirely **client-side**. Publishers do not need a backend, API keys, or any account with a third-party service.

---

## SDK Reference

The `@opencampaigns/sdk` TypeScript package is the core library backing all integrations.

### Modules

| Module | Key Exports | Purpose |
|---|---|---|
| `crypto` | `generatePrivateKey`, `getPubKeyFromSecret`, `signCampaigns`, `verifyCampaignsSignature` | Schnorr key management and signing |
| `nostr` | `NostrRelayClient` | Nostr pub/sub relay client |
| `identity` | `fetchAndValidateIdentity` | Manifest fetching and signature verification |
| `assets` | `resolveAssetUri`, `validateMediaConstraints` | IPFS/HTTP URI resolution |
| `tracking` | `constructTrackingUrl` | Affiliate/UTM URL builder |
| `ipfs` | `pushToIPFS`, `pullFromIPFS` | IPFS bridge *(requires client provider — not yet implemented)* |
| `types` | `OpenCampaignsSchema`, `Campaign`, `Publisher`, etc. | TypeScript type definitions |

### Dependencies

| Package | Role |
|---|---|
| `nostr-tools` | Nostr event creation, signing, verification, and relay pool |
| `@noble/curves` | Low-level secp256k1 Schnorr primitives (via `nostr-tools`) |

---

## Security Considerations

### What the Protocol Guarantees

- **Integrity**: No relay, publisher, or CDN can alter a campaign without invalidating its signature.
- **Authenticity**: Campaigns can be traced back to a specific secp256k1 keypair. Domain ownership is implicitly asserted by hosting the manifest at `/.well-known/`.
- **Availability**: IPFS fallback for assets means no single CDN outage or takedown can erase an ad.
- **Privacy**: User interest tags are declared locally in the browser extension. No interest data is transmitted to a third-party server.

### What the Protocol Does Not Guarantee (Yet)

- **Merchant identity to a real-world entity**: The protocol does not bind a pubkey to a legal business. Relay operators and Web-of-Trust scores serve as the organic trust layer.
- **Click fraud prevention at scale**: Cryptographic conversion proofs are the foundation, but relay-level fraud scoring algorithms are implementation-defined and community-operated.
- **IPFS pinning persistence**: The protocol specifies IPFS URIs but does not mandate a pinning provider. Merchants are responsible for ensuring their assets remain pinned.

### Key Management Best Practices

- Store the secp256k1 private key in a **secrets manager** or **environment variable** — never in source code or the manifest.
- **Rotate keys** by updating `publisher.pubkey` in the manifest and re-signing all campaigns. Old signatures from previous keys will become invalid.
- The Shopify App and WooCommerce plugin manage keys **in-memory** and use offline Schnorr key generation via the SDK.

---

*OpenCampaigns is open source. Contributions and protocol improvement proposals are welcome at [github.com/OpenCampaigns](https://github.com/OpenCampaigns).*
