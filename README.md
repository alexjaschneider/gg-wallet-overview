# GG Wallet

GG Wallet is a pre-launch, self-custodial multichain wallet and trading product in development. It is essentially a base layer for abstracted onchain finance. The goal is to give people one place to discover onchain assets, read market charts, and manage trading and wallet activity across supported networks, simplified to the degree that the user does not need to understand how to transact onchain to use the platform. It is designed for people exploring onchain markets and for active traders who want to spend less time switching between tools, and is easy enough to use that knowledge of transacting onchain isn't required. 

A cash management solution is being developed that allows for users to purchase assets on multiple chains without needing to manage bridging manually. Arbitrum is being considered as a host for cash sweeping, while the Robinhood Chain is being targeted for its tokenized stocks, as part of the roadmap for access to tokenized equities.

[Public landing page](https://gg-wallet-overview.fastforge2.chatgpt.site) · [Watch the narrated Alpha walkthrough (11:48)](assets/demo/gg-wallet-alpha-demo.mp4)

## What the Alpha demonstrates

The 11:48 narrated walkthrough shows Discover, the ARROW asset preview, BTC and DOGE market charts and order books on Hyperliquid testnet, and the community and activity prototypes. The spot ticket is a preview. The testnet footage shows market and order controls with a wallet connected. The activity preview uses fictional traders, simulated trades and sample engagement counters. Wallet funding, cross-chain execution, and trading competitions are discussed as roadmap work.

The screenshots below also document a separate verified Paper-mode session. In that session, a simulated allocation moved between Tokens and Perps. A simulated SOL purchase updated cash and the position, which persisted after refresh. Paper orders settle in the simulated account.

## Screenshots

**Discover**  
![GG Wallet Discover displaying perpetual markets in Paper mode](assets/screenshots/01-discover.png)

**Paper cash**  
![The Tokens and Perps cash allocations after a simulated transfer](assets/screenshots/02-paper-cash.png)

**SOL asset page and paper quote**  
![The Solana chart with a quoted simulated SOL purchase](assets/screenshots/03-sol-quote.png)

**Simulated spot fill**  
![The updated simulated SOL position and Tokens cash after the paper purchase](assets/screenshots/04-spot-paper-fill.png)

**Hyperliquid testnet**  
![The BTC testnet chart and order ticket with the wallet disconnected](assets/screenshots/05-btc-testnet.png)

## Multichain approach

Arbitrum and Robinhood Chain are integration targets within a broader multichain product. The goal is to make the active network, asset, available balance, and execution mode clear before a user acts. The Alpha walkthrough gives reviewers evidence of what works today. Chain-specific wallet and spot settlement flows are development milestones.

## Architecture overview

The Alpha brings market discovery, charts, order entry, and positions into one interface. Market-data integrations supply quotes and chart history. The paper account records simulated cash, fills, and positions. The testnet venue interface displays its own market data and order controls. User-controlled signing and network-specific funding and execution form the wallet roadmap.

## Roadmap

- Perps testnet experience already validated on testnet, ready to integrate with other onchain flows.
- Validate a crypto-funded spot flow from wallet connection and funding through quote, purchase, sale, and withdrawal. This involves developing and deploying an onchain cash management system to combine multiple user wallets into a seamless experience. This solution will integrate a separate Perps approved balance that can only be accessed in certain jurisdictions. Testnet success will be achieved before a mainnet release.
- Onboard with service providers to add permanent wallet and fiat onramp infrastructure.
- Curate token selection algorithm 
- UI overhaul to fix visual issues, TradingView integration, etc.
- Exercise network-specific wallet and execution flows on supported test networks, including work toward Arbitrum and Robinhood Chain integrations.
- Improve transaction status, error recovery, and network clarity ahead of a broader release.


