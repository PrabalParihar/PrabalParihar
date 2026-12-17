# Prabal Pratap Singh

**I build Uniswap v4 LP automation and AI agents that manage onchain liquidity.**
Building [CopyPool](https://copypools.com) and [Testimonia](https://testimonia.xyz). 6+ years of full-stack Web3. 10× hackathon winner.

[prabal.pro](https://prabal.pro) · [X @0xPrabalParihar](https://x.com/0xPrabalParihar) · [LinkedIn](https://www.linkedin.com/in/0xprabal) · [Book a call](https://calendly.com/0xprabal/call-with-prabal) · [prabalparihar95@gmail.com](mailto:prabalparihar95@gmail.com)

## Building now

- **[CopyPool](https://copypools.com)** — Uniswap v4–native liquidity management: LP automation for auto-range, auto-compound and exit. Live.
- **[Testimonia](https://testimonia.xyz)** — AI testimonials SaaS: WhatsApp and QR review capture, an approval inbox, and branded Reels, social images, Shopify widgets and a Wall of Love.
- **[Lettercape](https://lettercape.com)** — On-brand marketing emails: paste your website, get a brand kit, AI drafts and six pre-send checks, then drafts land in Klaviyo, Mailchimp, Omnisend, Brevo or HubSpot. Free beta.
- **[Shotcape](https://video.witlabs.org)** — Video storyboarding: turn a script or one-line idea into an editable, downloadable storyboard with presenter, voice and format directions. Interactive preview.
- **[Collabcape](https://creators.witlabs.org)** — Creator campaign workspace: discover creators, research their content and draft outreach, all grounded in your brand context. Interactive demo.
- Case studies and more work: **[prabal.pro](https://prabal.pro)**

## Merged upstream contributions

| Project | PR | What I fixed |
|---|---|---|
| [ElectricSQL / PGlite](https://github.com/electric-sql/pglite) | [#1160](https://github.com/electric-sql/pglite/pull/1160) | The socket server now frees a connection slot when a client errors out, so new clients stop getting refused after a few resets. |
| [ElectricSQL / PGlite](https://github.com/electric-sql/pglite) | [#1193](https://github.com/electric-sql/pglite/pull/1193) | `syncToFs()` now waits for a sync that is already queued, so data is really on disk when the call returns. |
| [LiteLLM](https://github.com/BerriAI/litellm) | [#48393](https://github.com/BerriAI/litellm/pull/48393) | Self-hosted vLLM chat responses now keep vLLM's stop_reason and token_ids on each choice and stream chunk instead of hiding them in a side field. |
| [Turso](https://github.com/tursodatabase/turso) | [#11913](https://github.com/tursodatabase/turso/pull/11913) | Renaming a table no longer renames another table's auto-index when their names share a prefix, which used to leave a database SQLite refused to open. |
| [Turso](https://github.com/tursodatabase/turso) | [#12236](https://github.com/tursodatabase/turso/pull/12236) | `ALTER TABLE ... RENAME COLUMN` no longer fails with "trigger table not found" when a TEMP trigger exists on a main table. |
| [Better Auth](https://github.com/better-auth/better-auth) | [#12744](https://github.com/better-auth/better-auth/pull/12744) (landed from [#11964](https://github.com/better-auth/better-auth/pull/11964)) | The client_id metadata document flow now checks the URL policy before it spends the fetch budget, and re-checks it for every caller. |
| [Oxc / oxc-node](https://github.com/oxc-project/oxc-node) | [#947](https://github.com/oxc-project/oxc-node/pull/947) | `require("@oxc-node/core/register")` now works from CommonJS instead of failing, so CJS projects can load the oxc-node register hook. |
| [Comet / Opik](https://github.com/comet-ml/opik) | [#9883](https://github.com/comet-ml/opik/pull/9883) | TypeScript LLM-judge parsers now reject blank strings and array scores instead of coercing them with `Number()`. |


## Selected open source

| Project | What it is |
|---|---|
| [blockless-wizard](https://github.com/PrabalParihar/blockless-wizard) | 🏆 ETHOnline 2024 winner, Best Developer Tooling. VS Code extension to scaffold and deploy Blockless apps. |
| [polyliquid](https://github.com/PrabalParihar/polyliquid) | ERC-4626 vault bundling stETH + rETH + sAVAX, Chainlink oracle rebalancing and CCIP cross-chain. [Demo](https://polyliquid.vercel.app) |
| [omni.monster](https://github.com/PrabalParihar/omni.monster) | Cross-chain DEX with trustless atomic swaps. [Demo](https://omni-monster.vercel.app) |
| [usdc-facilator](https://github.com/PrabalParihar/usdc-facilator) | Gasless USDC transfers with EIP-712 permit signatures and a relayer backend. |
| [rwa](https://github.com/PrabalParihar/rwa) | RWA invoice financing: senior/junior tranche tokens with a waterfall payout. Solidity + Node + Next.js. |
| [chainmate](https://github.com/PrabalParihar/chainmate) | AI crypto companion on Base: send and manage crypto by chatting. |
| [Certify](https://github.com/PrabalParihar/Certify) | Certification system using soulbound tokens. [Demo](https://ks-certify-dapp.netlify.app/) |

## Hackathon wins (10)

- **ETHGlobal Agentic Ethereum 2025** — Best Coinbase Developer Platform use
- **Seedify AI Agents Hackathon 2025** — Best Infra & Framework
- **EDU Chain Semester 2 Hackathon 2025** — Best DeFi
- **ETHGlobal Bangkok 2024** — Best Chronicle use
- **ETHOnline 2024** — Best Developer Tooling ([blockless-wizard](https://github.com/PrabalParihar/blockless-wizard))
- **Encode Club Bangkok Bitcoin Hackathon 2024** — 1st place
- **Hack FEVM** — Best DeFi
- **ETHGlobal HackFS** — Protocol Labs prize
- **ETHIndia 2022** — Huddle01 3rd prize, plus NFTPort, Covalent, ENS and StackOS, for Meet3Club
- **Polygon BUIDL IT 2021** — 1st prize, Best Web3 Integration with Trell, for NFTable

## Experience

- **Founder & builder** — CopyPool, Testimonia, Lettercape, Shotcape, Collabcape
- **Full Stack Blockchain Lead, Warlands** (October 2025–present) — Uniswap v4 liquidity automation
- **Blockchain Lead, OrzenHQ** (May 2026–September 2026)
- Earlier: KalpStudio, Mai Labs, CredShields

## Stack

Solidity and Uniswap v4 hooks · Foundry, Hardhat, Ethers.js · TypeScript, Next.js, React · Node.js, Go · PostgreSQL · AI agents · EVM chains

## Work with me

Open to remote founding-engineer and senior blockchain roles, plus contract work on DeFi, Uniswap v4 and AI × crypto.
[Book a call](https://calendly.com/0xprabal/call-with-prabal) or email [prabalparihar95@gmail.com](mailto:prabalparihar95@gmail.com).
