# feat(node): expose epoch stake APIs

The Rust crate lets a test control what `sol_get_epoch_stake` returns
through `set_epoch_stake`, `set_epoch_stakes` and `epoch_stake`. The Node
package had none of these, so a TS test of a program that reads epoch
stake had no way to set it up.

## Changes

Three new methods on `LiteSVM`, each a thin wrapper over the Rust method
of the same name:

- `epochStake(voteAccount)` returns the stake set for a vote account, or
  `0n` if none is set.
- `setEpochStake(voteAccount, stake)` sets one vote account's stake. A
  stake of `0n` removes it.
- `setEpochStakes([{ voteAccount, stake }, ...])` replaces all stakes. For
  a repeated vote account the last entry wins, and a `0n` entry removes it.

Both setters throw `Failed to set epoch stake(s): Epoch stake arithmetic
overflow` if the total would overflow a u64. When they throw, the
existing stakes are left unchanged, as in Rust.

The bindings follow the existing ones: addresses cross as `Uint8Array`
through `convert_pubkey`, amounts as `bigint` through `bigint_to_u64`, and
errors go through `to_js_error`. The list input is a `#[napi(object)]`
(`EpochStakeInput`), like `SlotHashInput`. `internal.d.ts` was
regenerated with `yarn build`.

Also added a changelog entry under Unreleased and a line in the
tutorial's "Other features" list.

## Testing

New `tests/epochStake.test.ts`:

- an unset vote account returns `0n`
- set, overwrite, then remove with `0n`
- `setEpochStake` overflow throws and leaves the second account unset
- `setEpochStakes` clears earlier stakes, keeps the last duplicate, and
  drops an account whose last entry is `0n`
- `setEpochStakes` overflow throws and keeps the previous stakes

Local results:

- `yarn test`: 35/35 pass (30 existing + 5 new)
- `yarn lint:js`: clean
- `cargo +nightly fmt --all -- --check`: clean
- `cargo clippy --workspace --all-targets -- -D warnings`: clean
- `tsc --noEmit`: clean

## Not included

- Fee structure getters and setters, and the transaction history getters,
  are also missing from Node. I'll send those as separate PRs.
- `epoch_total_stake` is not exposed. Happy to add it here if you want it.
