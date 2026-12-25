> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# dustsweep.xyz

Sweep every worthless token in your wallet with a single signature on Robinhood Chain (EVM chain 4663). That one signature covers the whole batch; each token also needs a one-off Permit2 approval the first time you sweep it.

**Non-custodial. Exact-amount approvals, per transaction. Source is public. Unaudited.**

That last word is not boilerplate. This contract interacts with arbitrary, attacker-controlled ERC20s and has been reviewed only by its author and some static analysers. Read it before you use it. That is the whole reason it is here.

## Why this exists

Two launchpads released roughly 63,000 tokens on this chain, then shut down their front ends. Noxa halted launches on 11 July 2026 and lost its domain five days later; Pons V1 also disabled launches. The tokens still exist, and their Uniswap V3 liquidity is still locked and funded. What is gone is the interface you would use to sell them.

## Layout

```
src/Sweeper.sol        batch entry point, holds no balance,
                       moves only what the Permit2 batch signed for
src/V3Adapter.sol      one token -> WETH via Uniswap V3 SwapRouter02
src/ISweepAdapter.sol  the adapter interface, single source of truth
test/                  Foundry tests, forked against chain 4663
app/                   Vite + React front end
CLAUDE.md              verified chain addresses and the traps
```

## Build

Dependencies are not committed. Install them first:

```bash
forge install foundry-rs/forge-std OpenZeppelin/openzeppelin-contracts
forge build
```

## Test

The test suite forks mainnet, so it needs a live RPC. `rhc` in `foundry.toml` reads `RHC_RPC_URL` from a gitignored `.env` (see `.env.example`). The public endpoint will not work for forking: Cloudflare fingerprints Foundry's HTTP stack and returns a challenge page instead of JSON.

```bash
forge test --fork-url rhc -vv
```

The adapter tests buy their own dust inside the fork instead of requiring pre-owned tokens. The Sweeper tests fork only to borrow the live Permit2 contract, so the EIP-712 batch signature path is genuinely exercised.

## Front end

```bash
cd app && npm install && npm run dev
```

Reads balances from the Blockscout API (no key required), quotes every held token against Uniswap V3 at all three fee tiers, and sorts the results into four piles: worth sweeping, costs more than it is worth, no route out, and not dust.

## Status

Live at <https://dustsweep.xyz>. Deployed on chain 4663, verified on Blockscout and Sourcify:

```
Sweeper    0x3b0AD85011d082C29C76F75F4aAf4674Dd416Cc2
V3Adapter  0x6B900fDF5B3C65bafb2A5Bff7624C6DB7dA05AA1
```

Unaudited. Fork-tested against real dead tokens, run through Aderyn, and used on the author's own wallet first. That is not an audit.

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
