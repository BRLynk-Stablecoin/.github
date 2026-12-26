<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/BRLynk-Stablecoin/.github/raw/main/profile/brlynk-horizontal-dark.png">
    <img src="brlynk-horizontal.png" alt="BRLynk" height="72">
  </picture>
</p>

<p align="center">
  <strong>A stablecoin pegged 1:1 to the Brazilian real.</strong><br/>
  Token ticker: <code>BRLK</code> · Built and maintained by <a href="https://ashar.finance">Ashar</a>
</p>

<p align="center">
  <a href="https://brlynk.ashar.finance">Live demo</a> ·
  <a href="#product-surfaces">Product surfaces</a> ·
  <a href="#design-and-figma">Design and Figma</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#security-model">Security model</a>
</p>

---

## What BRLynk is

**BRLynk** is a digital real: a token that always redeems for one Brazilian real, issued under
BRLynk's own brand and backed by reserves that BRLynk holds and reports.

Its first use is **card receivables**. A merchant that sells by card usually waits weeks for the
money. With BRLynk, approved card sales can turn into a `BRLK` balance sooner, held in a wallet
on the merchant's own phone in the **BRLK Merchant** app, with the Paymesh integration on the 2027
roadmap.

The platform is being built as a family of surfaces that share one **BRLynk ID / SSO**, one design
system and one API: four web applications and three native mobile apps.

| | |
|---|---|
| **Token** | `BRLK`, 1 BRLK = 1 BRL |
| **First network** | Ethereum (testnet first, mainnet after audit and pentest) |
| **Next networks** | Polygon, then Solana |
| **Control** | 2-of-3 multi-signature command account, held by BRLynk |
| **Builder** | Ashar, as BRLynk's technology team |

## Product surfaces

The product family covers the issuer, its direct counterparties and the end users of BRLK. The
screens below show the current interfaces with demo data.

### Web · one SPA, five surfaces

The `brlynk-web` app contains the public portal and the four role-based applications:

| Surface | For | What it does |
|---|---|---|
| **Portal + SSO** | Everyone | Product landing, demo accounts and the single sign-in that routes each role to its app |
| **Console** | BRLynk operators, approvers and auditors | Credentialing, operations (deposits, withdrawals and PIX, receivables), reserves, earnings and fees, treasury, pools and vaults, stable actions, transaction map, approvals, reports and access |
| **Minter** | Minters | Mint and redeem BRLK, wallets and whitelists, proof of ownership, orders and compliance |
| **PSAV** | PSAV / VASP partners | Client wallets, treasury, pending approvals, affiliated minters, liquidity pools, compliance, reports and audit |
| **Checkout Manager** | Checkout providers | Provider credentialing, merchant KYB queue, receivables and advances, own wallet, pools and minters, developer tools |

<table>
  <tr>
    <td width="50%"><img src="screens/console.png" width="100%" alt="BRLynk Console overview"/><br/><sub><b>Console</b> · overview</sub></td>
    <td width="50%"><img src="screens/minter.png" width="100%" alt="BRLynk Minter overview"/><br/><sub><b>Minter</b> · overview</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screens/psav.png" width="100%" alt="BRLynk PSAV overview"/><br/><sub><b>PSAV</b> · overview</sub></td>
    <td width="50%"><img src="screens/checkout.png" width="100%" alt="BRLynk Checkout Manager overview"/><br/><sub><b>Checkout Manager</b> · overview</sub></td>
  </tr>
</table>

### Mobile · three apps, one SDK

The native apps are built with Expo / React Native and share `@brlynk/mobile-sdk` for design
tokens, components, SSO and authenticated API calls.

| App | For | What it does |
|---|---|---|
| **BRLK Wallet** | End users | Balance, buy and sell with PIX, send and receive, swap and strategies |
| **BRLK Pools** | Liquidity providers, vault participants and liquidity managers | Pools and vaults, positions, deposits and withdrawals, fees received, wallet proof, pool and vault management |
| **BRLK Merchant** | Merchants | Balance, receivables and sales advances, swap, send and receive, external wallet and KYB status |

<p align="center">
  <img src="screens/wallet.png" alt="BRLK Wallet home" width="200"/>
  <img src="screens/pools.png" alt="BRLK Pools liquidity overview" width="200"/>
  <img src="screens/merchant.png" alt="BRLK Merchant home" width="200"/>
</p>
<p align="center"><sub><b>BRLK Wallet</b> · <b>BRLK Pools</b> · <b>BRLK Merchant</b> — demo data</sub></p>

The 2-of-3 approvals flow is part of the Console; a dedicated mobile approvals app is planned.

## How it works

```
 Merchant sells by card ──► Acquirer batch ──► BRLynk issues BRLK ──► Merchant wallet
                                                     ▲                         │
                                   BRL reserves ─────┘                         ▼
                                                              Swap to USDT · Redeem to BRL (PIX)
```

- **Issuance and redemption.** Every `BRLK` minted has a real on the reserve side; every
  redemption burns the tokens before the reais leave. Supply and backing are visible in the
  console at all times.
- **Liquidity pools and vaults.** Holders can swap `BRLK` against `USDT`/`USDC` and deposit into
  vaults. Liquidity managers create and manage pools and vaults, and BRLynk authorizes them in the
  Console. Fees are shown as fees received from swap volume, not as a promised yield.
- **Mobile wallets.** BRLK Wallet, BRLK Pools and BRLK Merchant share one BRLynk ID. The merchant
  wallet is designed so the key stays on the merchant's device and network fees are sponsored, so
  a merchant never needs to buy ETH to move their money.
- **Management console.** Credentialing, operations, reserves and treasury, stable actions, the
  transaction map, pools and vaults, approvals, reports, access, integrations, networks and audit
  in one place.
- **Partner apps.** Minter, PSAV and Checkout Manager give direct counterparties role-specific
  workflows with the same credentialing, approvals and evidence that BRLynk sees in the Console.

## Design and Figma

The product and design system are maintained in Figma, with each surface implemented in the code
repositories.

| Figma file | What it holds |
|---|---|
| [BRLynk · Admin Console](https://www.figma.com/design/Xn7V03ENF0c2hr8lArIah8/BRLynk-%C2%B7-Admin-Console) | Working file: the product pages for Portal, Console, Approvals, Minter, PSAV, Checkout, Merchant, End user, Liquidity & Vaults and Requests, Redeem & PJ Lending, plus the BRLynk design system |
| [BRLynk · Todas as telas](https://www.figma.com/design/WCydrvOZ2TgJUPrDFfeZE2/BRLynk-%C2%B7-Todas-as-telas?node-id=93-263) | Broad visual reference: 684 screens in the BRLynk blue identity |

The design system, product rules, Figma map (frame IDs and issue links) and exported screen
references live in `brlynk-uiux-knowledge` (private). It is the first place to look before
designing, building or reviewing any BRLynk interface. Tokens and components are implemented in
`brlynk-web` and `brlynk-mobile-sdk`.

## Security model

- **BRLynk holds the keys.** Ashar never receives, sees or stores a private key, seed phrase or
  signing device.
- **Two of three.** Every administrative action (mint limits, pause, blocklist, upgrades) needs
  two of three signers on the command account.
- **Fail closed.** An exceeded limit, missing data or an unresolved divergence blocks the operation
  instead of letting it through.
- **Role-based access and credentialing.** Operators propose, approvers sign and auditors read.
  Direct counterparties complete an eight-step credentialing flow before their wallets and limits
  are enabled.
- **Upgrades behind a timelock.** Contract upgrades are proposed with a 48-hour timelock before
  they take effect.
- **Audit before mainnet.** Mainnet only after an independent smart contract audit, a penetration
  test and the fix of every critical and high finding.

## Roadmap

| Stage | When | What ships |
|---|---|---|
| **Phase 1 · Implementation** | 7 Dec 2026 – 5 Mar 2027 | Token, issuing treasury and USDT vault on Ethereum testnet · 2-of-3 command account and key ceremonies · management console · merchant wallets and Paymesh integration · up to four partner integrations (BRL rails, liquidity, acquirer, KYC) · docs, event monitor and audit package |
| **Mobile v0.1** | Target 31 Mar 2027 | BRLK Wallet, BRLK Pools and BRLK Merchant on Expo / React Native · shared SDK and BRLynk ID · TestFlight builds |
| **Cycle 1** | 6 Mar – 6 Jun 2027 | Audit fixes · Polygon · pentest · mainnet decision by BRLynk · Solana starts |
| **Cycle 2** | 7 Jun – 6 Sep 2027 | Solana · first modules prioritised by BRLynk |
| **Cycle 3** | 7 Sep – 6 Dec 2027 | Evolution from the prioritised request list |

Planned windows are indicative. The mobile v0.1 workstream and new product surfaces follow
BRLynk's scope decisions, and mainnet go-live remains gated by audit, pentest and BRLynk's written
decision. Live progress is tracked in the **BRLynk Roadmap** project in this organisation.

## Repositories

| Repository | What it holds |
|---|---|
| `brlynk-contracts` | Solidity 0.8.28 contracts — BRLK token, IssuerRegistry, Vault and MockUSDT — Hardhat tests and Safe 2-of-3 deployment |
| `brlynk-server` | Go 1.24 API and execution backend: proposal cycle, MPC signing, Safe execution, indexer, SQLite and the SSO token endpoint |
| `brlynk-web` | Portal + Console, Minter, PSAV and Checkout Manager (React 18 + TypeScript + Vite) |
| `brlynk-wallet` | BRLK Wallet end-user app (Expo SDK 58 / React Native) |
| `brlynk-pools` | BRLK Pools — liquidity provider, vault participant and Liquidity Manager app (Expo / React Native) |
| `brlynk-merchant` | BRLK Merchant app (Expo / React Native) |
| `brlynk-mobile-sdk` | Shared mobile SDK: design tokens, native components, SSO / auth and API client |
| `brlynk-infra` | Deployment, scripts, operational docs, whitepaper and product documentation |
| `brlynk-observability` | Grafana, Prometheus, blackbox and chain / console exporters with provisioned dashboards |
| `brlynk-roadmap` | Milestones, deliverables, the 2027 schedule, delivery status, mainnet readiness gate and project health |
| `brlynk-uiux-knowledge` | Design system, product rules, Figma map, exported screen references and curated skills |
| `brlynk-wiki` | System wiki in Markdown (private mirror of the product package) |

Most repositories are private while the platform is under development. The stack is
Solidity / Hardhat, Go, React / Vite and React Native / Expo, with SQLite in the prototype and
PostgreSQL as the target, plus Grafana / Prometheus for observability.

## Who does what

**BRLynk** owns the product, the brand, the reserves, the keys, the infrastructure and every
relationship with merchants, partners and regulators. **Ashar** designs, builds and maintains the
technology, and never holds custody, issues tokens or sets prices.

---

<p align="center"><sub>BRLynk · <code>BRLK</code> · Technology by <a href="https://ashar.finance">Ashar</a><br/>
Not an investment offer. Testnet only until audit and BRLynk's written go-live decision.</sub></p>
