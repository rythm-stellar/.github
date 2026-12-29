# Rythm

**Move USDC between Stellar and other chains from any Stellar wallet, without holding XLM.**

Rythm makes Stellar a place to start from. Hold USDC where it's cheapest to move, then send it to Ethereum, Base
or Arbitrum in one step, or bring it in from those chains, with the Stellar wallet you already use on desktop or
phone. It runs on Circle's Cross-Chain Transfer Protocol (CCTP V2), so what arrives is native USDC: no wrapped
tokens and no liquidity pools.

**What makes it Stellar-first**

- Any Stellar wallet: Varial (formerly Freighter), xBull, Albedo, LOBSTR, Hana and Rabet, plus phone wallets over WalletConnect.
- No XLM needed (coming next): fee-bump transactions and sponsored reserves let Rythm cover network fees and trustline reserves.
- Non-custodial: Circle attests the recipient, so no one in the middle can redirect a transfer.

**Repositories**

| Repo | What it is |
|---|---|
| [`app`](https://github.com/rythm-stellar/app) | The Stellar-first website (mobile app later). Start here: its README tells the full story. |
| [`relayer`](https://github.com/rythm-stellar/relayer) | Completes transfers in both directions and pays network fees. |
| [`cctp_sdk`](https://github.com/rythm-stellar/cctp_sdk) | The chain-neutral CCTP V2 engine: TypeScript SDK and Soroban receiver contracts. |

**Status:** pre-alpha, testnet only. Contributions are welcome; we're applying to the Drips Stellar Wave.

Rythm is independent and not affiliated with Circle or the Stellar Development Foundation.
