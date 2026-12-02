# P1 Protocol

**On-chain motorsport payout infrastructure. Built on Base.**

> *What's advertised lands in your wallet — minus cents.*

[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](LICENSE)
[![Built on Base](https://img.shields.io/badge/Built%20on-Base-0052FF)](https://base.org)
[![Testnet](https://img.shields.io/badge/Status-Testnet%20Q4%202027-yellow)]()

---

## Overview

P1 Protocol replaces race purse banking overhead with transparent, trustless USDC payouts on Base.

Traditional race payouts move through banks, wire transfers, and check runs — each step taking a cut, adding delay, and introducing failure points. P1 strips that entire layer out. The promoter funds the purse on-chain before the green flag. Results are submitted by a neutral oracle. Racers claim USDC directly to any wallet they choose.

**Gas fees plus protocol percentage. Nothing else.**

---

## How It Works

1. **Fund** — Promoter deposits USDC into the race contract before the event. Funds are locked on-chain, visible to anyone.
2. **Race** — The event runs normally. No changes to how the race is conducted.
3. **Results** — Oracle service submits finishing order on-chain. Two-step finalization with protest window for disputed results.
4. **Claim** — Each finisher claims their own USDC payout. Pull-payment pattern — no batch push, no single point of failure.

---

## Architecture

```
contracts/
├── PurseContract.sol       # Core race purse — fund, finalize, confirm, claim
├── interfaces/
│   └── IP1Oracle.sol       # Oracle interface for results submission
└── lib/
    └── PayoutMath.sol      # Position-weighted payout distribution

test/
├── PurseContract.t.sol     # Full Foundry test suite
├── fuzz/
│   └── PayoutFuzz.t.sol    # Fuzz tests — payout math, dust checks
└── invariant/
    └── Invariants.t.sol    # Invariant tests — conservation of funds

script/
└── Deploy.s.sol            # Base Sepolia deployment script
```

### Core Design Decisions

**Pull Payment Pattern**
Payouts are recorded in a `pendingPayouts` mapping. Each racer calls `claim()` independently. A USDC circle-blacklisted address affects only that address — the rest of the field is never impacted.

**Two-Step Finalization**
`finalizeRace()` sets provisional results and opens a protest window. `confirmResults()` releases funds after the window closes. For iRacing V1, the sim adjudicates penalties automatically — protest window is minimal.

**Separated Access Control**
OpenZeppelin `AccessControl` with distinct roles:
- `FUNDER_ROLE` — promoter multisig, controls purse deposit
- `RESULTS_ROLE` — oracle service only, submits finishing order
- `ADMIN_ROLE` — protocol multisig, emergency functions only
- `PAUSER_ROLE` — circuit breaker

Fund control and results submission are explicitly separated. The promoter cannot unilaterally alter payouts after funding.

**USDC on Base**
Stablecoin payout — no volatility between race day and claim. Base for sub-cent gas costs and ecosystem alignment.

---

## Deployment Tiers

| Tier | Series Type | Oracle | Status |
|------|------------|--------|--------|
| V1 | Sim Racing (iRacing) | iRacing API | 🔵 Planned |
| V2 | Local / Regional | P1 Dashboard (manual) | 🔵 Planned |
| V3 | Sanctioned Series | MyLaps timing feed | 🔵 Planned |

---

## Development

### Prerequisites

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### Build

```bash
forge build
```

### Test

```bash
forge test
forge test --gas-report
```

### Deploy to Base Sepolia

```bash
forge script script/Deploy.s.sol \
  --rpc-url base_sepolia \
  --broadcast \
  --verify
```

---

## Security

This protocol handles real value. Security is not an afterthought.

- Full Foundry test suite including edge cases: USDC blacklist, protest window, amended results, emergency pause, payout math dust checks
- Slither static analysis on every commit
- OpenZeppelin battle-tested dependencies throughout
- Minimal codebase surface area by design
- Public testnet deployment for community review before any mainnet deployment

**Found a vulnerability?** Please report to [security@p1protocol.xyz](mailto:security@p1protocol.xyz).

Responsible disclosure is appreciated. Do not submit findings to public issue trackers.

---

## Roadmap

- [ ] `PurseContract.sol` core implementation
- [ ] Full Foundry test suite
- [ ] Payout math — 40-car field validation
- [ ] iRacing oracle service
- [ ] Base Sepolia testnet deployment
- [ ] 40-wallet demo — documented transaction hashes
- [ ] Public announcement
- [ ] iRacing league pilot
- [ ] Mainnet deployment

**Target: Testnet demo live Q4 2027**

---

## License

MIT — see [LICENSE](LICENSE)

---

*P1 Protocol is not affiliated with iRacing, NASCAR, or any sanctioning body.*  
*USDC is a product of Circle Internet Financial.*
