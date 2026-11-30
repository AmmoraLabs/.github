<div align="center">
  <img src="https://raw.githubusercontent.com/AmmoraLabs/.github/main/profile/assets/ammora-social-preview.png" alt="Ammora" width="600">
  <h1>Liquidity infrastructure on GIWA</h1>
  <p>Ammora gives tokens a market from their first trade. Teams can launch on an on-chain bonding curve, graduate to a liquidity pool, or create markets for existing assets. Traders and liquidity providers can swap, manage positions and claim earned fees.</p>
  <p><a href="https://app.ammora.org/explore"><strong>Explore markets</strong></a> · <a href="https://docs.ammora.org/demos/launchpad.html">Launchpad demo</a> · <a href="https://ammora.org/waitlist">Season 2</a> · <a href="https://docs.ammora.org/">Ammora Docs</a> · <a href="https://ammora.org/">Website</a></p>
</div>

## Use Ammora

| In the app | What you can do |
| --- | --- |
| [Explore](https://app.ammora.org/explore) | Discover tokens and pools, inspect charts, and compare liquidity, volume and pool fees. |
| [Launch](https://app.ammora.org/launch) | Create a token and its bonding curve, or follow an existing launch from its first trade to graduation. |
| [Swap](https://app.ammora.org/swap) | Review a quote, price impact and minimum received before trading a supported pair. |
| [Liquidity](https://app.ammora.org/liquidity) | Create a pool or choose how to allocate liquidity across bins or price ranges. |
| [Portfolio](https://app.ammora.org/portfolio) · [Fees](https://app.ammora.org/fees) | View wallet positions and activity, manage liquidity, and claim fees available to your wallet. |

The app may ask for beta access. The interactive [Launchpad demo](https://docs.ammora.org/demos/launchpad.html) uses sample data and opens without a wallet. You can explore the launch, trade, revenue and vesting screens there.

The public [Season 2 dashboard](https://ammora.org/waitlist) covers testnet missions, swaps, staking, Prize, referrals and the leaderboard.

## Build with Ammora

Ammora runs on **GIWA Sepolia (chain ID `91342`)**. Use the public guides and on-chain examples to review a feature before integrating it.

```mermaid
flowchart LR
  Token[New token] --> Curve[ALC bonding curve]
  Curve -->|Graduation| Range[ARL liquidity pool]
  Pair[Existing token pair] --> Bin[ALMM bin pool]
  Range --> Fees[Positions and fees]
  Bin --> Fees
```

| Feature | What you can build | Public walkthrough |
| --- | --- | --- |
| **ALC · Ammora Launch Curve** | A launchpad with reusable curve configurations, token issuance, early trading and graduation into an ARL pool. | [Launchpad guide](https://docs.ammora.org/guides/launchpad) |
| **ALMM · Ammora Liquidity Market Maker** | Markets for existing token pairs with fixed-price liquidity bins and configurable position distributions. | [ALMM guide](https://docs.ammora.org/guides/src-almm-readme) |
| **ARL · Ammora Range Liquidity** | Concentrated or compounding pools, with position management and post-graduation swaps. | [ARL guide](https://docs.ammora.org/guides/src-arl-readme) |
| **Swap quotes and routing** | A trading interface that previews a supported route, token approvals, quote expiry and minimum output before wallet signing. | [Read-only routing](https://docs.ammora.org/guides/src-routing-readme) |
| **Fee sharing** | Claim launch and liquidity fees for authorized recipients, or distribute revenue among multiple recipients with weighted shares. | [Fee sharing guide](https://docs.ammora.org/guides/fee-sharing) |
| **Market data** | Read indexed market metrics, including liquidity and historical swap activity, for a market page or dashboard. | [Live tAMM/WETH metrics](https://api-ec2.ammora.org/v1/pools/91342/0x1ef92a6a9bb4bbed2b385dd5e688f88e7965bcf8/metrics) |

Partners can start with the [stablecoin integration guide](https://docs.ammora.org/guides/stablecoin-partner). Builders using AI tools can follow the [AI launchpad guide](https://docs.ammora.org/#launchpad-builder) or the [agent integration walkthrough](https://docs.ammora.org/guides/agent-launchpad).

## npm libraries and Ammora Docs

| Package | Use it for |
| --- | --- |
| [`@ammora-protocol/sdk`](https://www.npmjs.com/package/@ammora-protocol/sdk) | The TypeScript SDK for contract ABIs, deployment catalogs, quotes and unsigned transaction plans for launches, swaps, liquidity and fees. |
| [`@ammora-protocol/math`](https://www.npmjs.com/package/@ammora-protocol/math) | Standalone `bigint` math for bonding curves, bin and range liquidity, quote calculations and fees. The core SDK brings its own Math dependency. |
| [`@ammora-protocol/nft-sdk` · Beta](https://www.npmjs.com/package/@ammora-protocol/nft-sdk) | A separate library for NFT minting, collections and asset integrations on supported testnets. [NFT SDK docs](https://docs.ammora.org/nft) |

Install the core SDK in a Node.js project.

```sh
npm install @ammora-protocol/sdk viem
```

[Ammora Docs](https://docs.ammora.org/) explains the products and how to integrate them. Use the [SDK quickstart](https://docs.ammora.org/guides/sdk-quickstart) to install the SDK and check the deployment catalog. The [example library](https://docs.ammora.org/examples) lets you inspect runnable code by task, from reading a quote to creating a launch or managing a liquidity position.

## Inspect the code and on-chain evidence

| Public repository | What's inside |
| --- | --- |
| [`ammora-contract`](https://github.com/AmmoraLabs/ammora-contract) | Selected ALC, ALMM and ARL Solidity sources, GIWA deployment addresses, transaction receipts and a read-only verification script. |
| [`ammora-examples`](https://github.com/AmmoraLabs/ammora-examples) | Runnable TypeScript examples for launchpads, swaps, liquidity and fee claims, with a pinned SDK version. |

Follow a launch from **token creation → curve trade → graduation → pool swap → fee claim** in the [GIWA transaction walkthrough](https://github.com/AmmoraLabs/ammora-contract/blob/main/CONTRACTS.md#alc-to-arl-transaction-walkthrough). The [verified ALMM example](https://github.com/AmmoraLabs/ammora-contract/blob/main/CONTRACTS.md#almm-bin-liquidity) links the separate pool creation and liquidity deposit receipts.

## Community

[Announcements on X](https://x.com/AmmoraHQ) · [Telegram announcements](https://t.me/Ammora_official) · [Community chat](https://t.me/Ammora_official_chat)
