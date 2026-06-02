# azup-2

Governance payload that performs the Aztec **v5 rollup upgrade**: it swaps the canonical
rollup to v5 and the reward distributor to its v5 replacement in a single atomic proposal.

Standalone extract of the Solidity from
[AztecProtocol/aztec-packages#23752](https://github.com/AztecProtocol/aztec-packages/pull/23752).

## What it does

The v5 rollup binds its reward distributor address immutably at construction (AZIP-2), so
moving to a new distributor requires deploying a new rollup whose constructor was given the
new distributor. `V5UpgradePayload` (`src/V5UpgradePayload.sol`) completes that swap. Its
`getActions()` returns four actions, executed atomically when governance accepts the payload:

1. **Drain the old distributor** — `oldDistributor.recover(asset, newDistributor, amount)`,
   using the legacy v4 `recover(address,address,uint256)` selector. Run first, while the
   drain ceiling `availableTo(canonical) = balance - aggregateDebt` still applies to the v4
   distributor. `amount` is sized to `balance - aggregateDebt`, so earmarked-but-not-canonical
   funds (`aggregateDebt`) stay in v4 and remain claimable there.
2. **`Registry.addRollup(NEW_ROLLUP)`** — makes the v5 rollup canonical.
3. **`Registry.updateRewardDistributor(NEW_REWARD_DISTRIBUTOR)`** — points the registry at the
   new distributor so downstream readers discover it.
4. **`GSE.addRollup(NEW_ROLLUP)`** — registers v5 with the GSE so attesters follow it without
   redepositing.

`OLD_REWARD_DISTRIBUTOR` is captured at construction from `Registry.getRewardDistributor()`.
If the registry's distributor pointer changes between deploying this payload and executing it,
redeploy the payload.

The v4 reward distributor exposes the legacy `recover(address asset, address to, uint256 amount)`
signature; the v5 distributor renames this to `recoverFrom(address from, ...)`. The legacy
selector is hard-coded in the payload because the v4 interface no longer exists in the source
tree.

## Setup

```bash
git submodule update --init --recursive
forge build
```

Submodules are pinned to:

- `lib/l1-contracts` → [`v5.0.0-nightly.20260601`](https://github.com/AztecProtocol/l1-contracts/releases/tag/v5.0.0-nightly.20260601)
- `lib/openzeppelin-contracts` → `v5.1.0`
- `lib/forge-std` → `v1.9.4`

## Test

```bash
forge test -vvv
```

`test/V5UpgradePayload.t.sol` stands up a real `Registry`, `GSE`, `RewardDistributor`, and
`TestERC20`, plus a `LegacyRewardDistributorMock` matching the still-deployed v4 distributor's
surface, and verifies:

- The constructor captures `OLD_REWARD_DISTRIBUTOR`, `NEW_REWARD_DISTRIBUTOR`, `NEW_ROLLUP`,
  `ASSET`, and `REGISTRY`.
- `getActions()` returns the four actions with the correct targets and calldata, including the
  drain sized to `balance - aggregateDebt`.
- Executing the actions as governance drains the old distributor (leaving exactly
  `aggregateDebt`), funds the new distributor, makes v5 canonical, and repoints the registry.
- The drain handles the no-earmarked-funds case (full balance moves).
- The owner-gated drain reverts when the caller is not governance.

## Scope

This repo reproduces the self-contained governance payload and its unit tests. The full PR
also adds a deploy script (`DeployRollupForUpgradeV5.s.sol`), a reward-boost config change, and
a TypeScript launcher; those live in the aztec-packages deploy pipeline because they depend on
the complete rollup-deployment library and are out of scope for this standalone payload repo.
