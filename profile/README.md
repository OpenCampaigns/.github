# OpenCampaigns Manifesto: The Decentralized Ad Network

## The Problem

For over two decades, the internet’s economic engine has been dominated by a handful of centralized gatekeepers. These mega-platforms dictate who sees what, extract enormous rents from both advertisers and creators, track users across the web, and optimize their algorithms for paid traffic rather than organic, intent-driven discovery. 

Publishers forfeit their direct relationships with audiences, advertisers pay exorbitant fees for opaque metrics, and users are subjected to invasive surveillance capitalism.

## The Idea: A Universal, Decentralized Marketing Network

**OpenCampaigns** is an open, distributed protocol designed to dismantle the centralized advertising monopoly. It establishes a peer-to-peer economic layer for the internet where publishers, advertisers, and users interact directly, securely, and transparently.

Instead of a single corporate entity matching ads to users, OpenCampaigns replaces the black box with an open-source decentralized architecture. It focuses on targeting real user interests rather than algorithmic manipulation.

## Core Objective

Our mission is to create a free and open-source alternative to Google Ads and Meta. We envision a web where:
1. **Users** have absolute control over their intents and what commercial content they see.
2. **Publishers** earn their fair share without intermediaries taking a cut.
3. **Merchants** can syndicate their offers globally without paying the toll of a centralized ad exchange.

## Architecture

OpenCampaigns leverages a composite architecture of proven decentralized technologies:

### 1. The Protocol (OpenCampaigns JSON)
Every participant hosts their own campaigns in a simple, standardized format (`/.well-known/opencampaigns.json`). This file acts as the official, cryptographic source of truth for their offers, discounts, and affiliate programs.

### 2. Peer-to-Peer Storage (IPFS)
To ensure ad assets (images, videos, metadata) cannot be taken down or altered, media is pinned to the InterPlanetary File System (IPFS). The network utilizes hybrid URIs—falling back to decentralized IPFS if centralized CDNs fail.

### 3. The Discovery Backbone (Nostr)
OpenCampaigns uses the Nostr protocol as its event distribution nervous system. When a merchant creates a campaign, it is broadcasted as a digitally signed Nostr event (Kind 27333). Any participating website, app, or node can act as a relay, propagating these events across the globe instantly.

### 4. Intent-Driven User Filters (The Extension)
Users define what they want to see directly in their browser. By installing the OpenCampaigns Chrome Extension, users explicitly opt-in to themes (e.g., "software, fitness") and explicitly block others (e.g., NSFW content). The extension intercepts the Nostr events and dynamically injects the appropriate campaigns seamlessly into websites, entirely bypassing the surveillance machine.

## How It Works in Practice

1. **The Merchant**: A store owner using WooCommerce, Magento, or Shopify installs an OpenCampaigns plugin. They check a box next to a product to "Publish to OpenCampaigns." The plugin generates a cryptographic Schnorr signature and broadcasts the campaign to Nostr relays.
2. **The Infrastructure**: The campaign propagates through decentralized relays. The creative assets are pinned to IPFS. No central server ever holds the master database.
3. **The User**: A user, reading a blog, has their OpenCampaigns browser extension active, indicating an interest in "ergonomic chairs". The extension pulls the matching campaigns from the relay.
4. **The Publisher**: The blog publisher, utilizing the `@opencampaigns/display` Web Component `<open-campaign>`, provides an autonomous "slot" on their page. The extension fills this slot with the highly relevant, cryptographically verified ad.
5. **The Conversion**: The user clicks the ad, standard tracking parameters securely map the conversion back to the publisher, and the publisher earns direct revenue from the merchant. 

## Trust & Verification

Fraud prevention is built into the protocol natively:
- **Digital Signatures:** Campaigns are cryptographically signed (secp256k1) ensuring nobody can forge or alter a merchant's offer.
- **Verified Conversions:** Actions and affiliate conversions yield signed proofs, building a Web-of-Trust. Good actors organically surface to the top of relay algorithms, while malicious actors are statistically filtered out by the community.

## The Future

OpenCampaigns is the foundation of a self-sovereign commercial internet. By making the infrastructure open source, decentralized, and governed by its users, we are returning the internet to its original promise: a network of peers, freely discovering and exchanging value.
