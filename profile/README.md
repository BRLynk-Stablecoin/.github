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
  <a href="https://brlynk.ashar.finance">Console demo</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#security-model">Security model</a>
</p>

---

## What BRLynk is

**BRLynk** is a digital real: a token that always redeems for one Brazilian real, issued under
BRLynk's own brand and backed by reserves that BRLynk holds and reports.

Its first use is **card receivables**. A merchant that sells by card usually waits weeks for the
money. With BRLynk, approved card sales can turn into a `BRLK` balance sooner, held in a wallet
on the merchant's own phone, inside the Paymesh app they already use.

| | |
|---|---|
| **Token** | `BRLK`, 1 BRLK = 1 BRL |
| **First network** | Ethereum (testnet first, mainnet after audit and pentest) |
| **Next networks** | Polygon, then Solana |
| **Control** | 2-of-3 multi-signature command account, held by BRLynk |
| **Builder** | Ashar, as BRLynk's technology team |

## How it works

```
 Merchant sells by card ──► Acquirer batch ──► BRLynk issues BRLK ──► Merchant wallet (Paymesh app)
                                                     ▲                         │
                                   BRL reserves ─────┘                         ▼
                                                              Swap to USDT · Redeem to BRL (PIX)
```

- **Issuance and redemption.** Every `BRLK` minted has a real on the reserve side; every
  redemption burns the tokens before the reais leave. Supply and backing are visible in the
  console at all times.
- **Liquidity vault.** A USDT vault lets holders swap `BRLK` ⇄ `USDT` at a price set by BRLynk.
- **Merchant wallets.** Smart wallets with the key on the merchant's device and sponsored network
  fees, so a merchant never needs to buy ETH to move their money.
- **Management console.** Issuance, approvals, treasury and vault, backing, wallets, reports,
  access roles, integrations, networks and incidents, in one place.

<p align="center">
  <img src="console-overview.png" alt="BRLynk Console, overview screen" width="880"/>
</p>
<p align="center"><sub>BRLynk Console · overview (demo data)</sub></p>

## Security model

- **BRLynk holds the keys.** Ashar never receives, sees or stores a private key, seed phrase or
  signing device.
- **Two of three.** Every administrative action (mint limits, pause, blocklist, upgrades) needs
  two of three signers on the command account.
- **Fail closed.** An exceeded limit, missing data or an unresolved divergence blocks the operation
  instead of letting it through.
- **Upgrades behind a timelock.** Contract upgrades are proposed with a 48-hour timelock before
  they take effect.
- **Audit before mainnet.** Mainnet only after an independent smart contract audit, a penetration
  test and the fix of every critical and high finding.

## Roadmap

| Stage | When | What ships |
|---|---|---|
| **Phase 1 · Implementation** | Dec 2026 – Mar 2027 | Token, treasury and USDT vault on Ethereum testnet · 2-of-3 command account and key ceremonies · management console · merchant wallets and Paymesh integration · up to four partner integrations (BRL rails, liquidity, acquirer, KYC) · docs, event monitor and audit package |
| **Cycle 1** | Mar – Jun 2027 | Audit fixes · Polygon · pentest · mainnet decision by BRLynk · Solana starts |
| **Cycle 2** | Jun – Sep 2027 | Solana · first modules prioritised by BRLynk |
| **Cycle 3** | Sep – Dec 2027 | Evolution from the prioritised request list |

Live progress: the **BRLynk Roadmap** project in this organisation.

## Repositories

| Repository | What it holds |
|---|---|
| `brlynk-contracts` | Solidity contracts (token, issuing treasury, USDT vault), Foundry tests |
| `brlynk-server` | Go backend: API, issuance and redemption orchestration, indexer, signer |
| `brlynk-web` | BRLynk Console (React + Vite) |
| `brlynk-infra` | Deployment, scripts and operational docs |
| `brlynk-roadmap` | Milestones, deliverables and the schedule |

Most repositories are private while the platform is under audit.

## Who does what

**BRLynk** owns the product, the brand, the reserves, the keys, the infrastructure and every
relationship with merchants, partners and regulators. **Ashar** designs, builds and maintains the
technology, and never holds custody, issues tokens or sets prices.

---

<p align="center"><sub>BRLynk · <code>BRLK</code> · Technology by <a href="https://ashar.finance">Ashar</a><br/>
Not an investment offer. Testnet only until audit and BRLynk's written go-live decision.</sub></p>
