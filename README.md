Project Description
The Soroban-NFT-Gallery-Hook provides the easiest way for frontend developers to display NFTs in their Stellar dApps. It handles the heavy lifting of fetching on-chain metadata, resolving IPFS links, and managing loading states for digital collectibles.

Technical Architecture
UseNFT Hook: A custom hook that returns metadata, owner info, and media URI for any Soroban contract ID.

Caching: Uses TanStack Query to ensure that NFT data is only fetched once and shared across components.

UI Components: Includes "Card" and "Grid" components pre-styled with Tailwind CSS.

🌊 Drips Wave Program
This repository is an active participant in the Drips Wave Program.

How to contribute:

Register: Sign up at Drips.network.

Claim an Issue:

Trivial (100 pts): Styling a "Skeleton Loader" for the NFT Card.

Medium (150 pts): Adding support for video/3D model previews.

High (200 pts): Implementing a "Marketplace Hook" for basic buy/sell interactions.

Submit & Earn: Rewards are streamed upon PR approval and merge.

Project Structure
Plaintext
├── src/
│   ├── hooks/       # Core React hooks (useNFT, useGallery)
│   ├── components/  # Ready-to-use Gallery UI
│   └── providers/   # Context providers for API/RPC config
└── tests/           # Testing hooks with MSW (Mock Service Worker)
