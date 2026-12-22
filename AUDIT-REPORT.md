# Final audit CCIP-028 (PR #14) — ccd015 book, dev pay, ccd016 vault, activation

Commit tested: `bd92d95` (branch `test/pr14-edge-sims`, the commit the bounty
names). Read first: `SPEC-ccd015-pool-book.md`,
`README-review-pr14-settle-finish.md`, then all four in-scope contracts.
Evidence: exact call traces with numbers below (no on-chain transactions).
This is a first filed version; coverage stated honestly at the end.

## Dedup — credited, not re-claimed

Checked before filing: all 29 submissions of the previous bounty
`mxv3m06w` and the 1 submission already on this bounty
(`mxy6ybcr0786753e0ca1`, Twin Cypher: dev-pay principal not checked at
activation; `router-swap-split-dia` fallback allowance). Already reported
by others and not claimed here: dev-pay unbound principal (also
`mxxkfjuk99201dc77f96` in mxv3m06w), withdraw tx-sender/post-condition,
P below SCALE_FACTOR and S-precision loss, zero-price pools at par=1,
sellers=0 dues lock and 1-uMIA dust lock, pay-devs at held=1, bare
`set-paused false` lifting the freeze, extension-wide DAO gate,
set-min-deposit bound, dust clear resetting the epoch, late-deposit
dilution / marginal-deposit price lift, claim-for crystallising fractional
gain/principal. Nothing from the bounty's not-paid list is re-claimed.
The findings below are distinct from all of those.

## F1 (Medium): new sBTC joining an elapsed/near-end vault window skips the maker phase entirely and is immediately liquidatable at the −1% floor by anyone

`ccd016-swap-vault-mia-v2.clar`: `fund-from-treasury` L296-315,
`restarts-window` L347-363, `MIN_RESTART_SATS = 500_000` L68,
`router-swap` L520-531 (permissionless once `window-elapsed`),
`floor-of` L1042-1044 (mid × (1 − slippage-bps); activation sets
slippage to 100 bps, i.e. a −1% floor).

A funding only (re)opens the patience/maker window when the vault is
empty, no batch clock is set, or `restarts-window` holds:
`(elapsed AND held ≤ 72)` OR `(amount ≥ 500_000 AND amount ≥ held)`,
where `held` is wallet + Jing market sBTC. Two reachable states break
the stated intent ("a real batch never joins a window a dust seed
opened", L302-303; maker-first patience phase, L421ff):

Trace A (elapsed window, large top-up): batch clock at H, window 288
blocks (activation value). At H+288 the window has elapsed with
900,000 sats still unsold in the wallet (`held = 900_000`). The rewards
treasury receives 800,000 new sats; anyone calls `fund-from-treasury`.
`is-empty` is false (900,000 > 72), `batch-start` is some, and
`restarts-window(800_000)` is false: elapsed but `held > 72`, and
although `800_000 ≥ 500_000`, `800_000 < held = 900_000`. So
`can-open-window = false`, the clock stays elapsed, and the fresh
800,000 sats never rest on the Jing book as a maker peg. In the very
next block anyone may call `router-swap` and sell a full 1,000,000-sat
chunk (old + new money together) down to the floor `mid × 0.99`.
The new money's maker phase is zero blocks; the loss versus a maker
fill near mid is bounded by the 1% slippage band: up to ~8,000 sats
worth of STX on this trace, taken by whichever taker/AMM leg fills at
the floor. No privileged call is needed: funding and `router-swap`
are both permissionless, so the timing can be chosen by the party who
profits from the floor fill.

Trace B (dust seed, sub-threshold real batch): 100 sats land in the
rewards treasury and are funded at H, opening the window
(`held = 100 > ROUTER_SLACK_SATS = 72`, so `is-empty` is false from
then on). At H+287 a real 400,000-sat reward arrives and is funded:
`restarts-window(400_000)` is false because `400_000 < 500_000`, even
though the new money is 4,000× what the window was opened for. The
400,000 sats get one block of maker phase, then the same
permissionless floor liquidation as trace A (bound ~4,000 sats worth
of STX). The 500,000-sat absolute threshold is what fails here: the
guard compares the new amount with `held` only above the threshold,
so any real batch under 500,000 sats inherits whatever clock a
>72-sat seed started, and any batch smaller than the leftovers
inherits an already-elapsed clock.

This is not the known dust-seed case the comment cites (that one is
handled by `is-empty` when `held ≤ 72`); it is the converse: real new
money, comparable to or far larger than what is held, denied a maker
window because of an absolute threshold and the `amount ≥ held`
conjunct.

Fix: restart the window whenever the new money dominates what the
clock was opened for, without the absolute floor — e.g.
`restarts-window` := `(elapsed AND held ≤ ROUTER_SLACK_SATS) OR
(amount > held)` (trace A: 800,000 < 900,000 still joins, so if the
intent is that *any* material top-up after elapsed gets a maker
phase, use `(elapsed AND amount > ROUTER_SLACK_SATS) OR
(amount ≥ 500_000 AND amount > held)` and state the chosen policy in
the spec). At minimum, drop `MIN_RESTART_SATS` when `held` is dust
(trace B) and restart on elapsed top-ups above slack (trace A).

## F2 (Low, privileged): vault `sweep` has no retired/empty guard — it drains a live batch and the book's STX proceeds to the rewards treasury

`ccd016…clar:957-990` (`sweep`). The comment scopes it to a retired
vault keeping "its dust (≤ ROUTER_SLACK_SATS sBTC) and the Pyth fee
reserve (STX), and nothing else can move them". The code checks only
`is-dao-or-extension` (any base-dao extension, not just the DAO) and
then transfers the vault's *entire* sBTC balance and *entire* STX
balance to `REWARDS_TREASURY`. Mid-batch this pulls resting-batch
sBTC out from under the window clock (the clock is not cleared) and,
worse, reroutes STX sale proceeds that `fuel-fair-book` exists to
send to the ccd015 book (L389-419) back to the rewards treasury,
starving that epoch's clear; `fund-from-treasury` can re-pull the
sBTC but nothing pulls STX from the rewards treasury to the book.
Honest severity Low: it needs a DAO/extension call path, the funds
land in the DAO's own treasury (not stolen), and the extension-wide
gate itself was already reported in mxv3m06w — this is the specific
unguarded drain the sweep comment says should not exist. Fix: assert
`is-empty` and no live batch clock (or cap both transfers at
`ROUTER_SLACK_SATS` / `pyth-fee-budget`) in `sweep`.

## F3 (Low, DAO-only): `router-swap-split` floor check can underflow-abort when the Velar leg is the unsold part

`ccd016…clar:648-656`: the post-swap floor assert computes
`floor-out (- (+ jing zest dlmm xyk) (get unsold result)) limit`
plus the Velar term. `unsold` is the router's total unsold across all
legs, Velar included. If the non-Velar legs sell fully and part of
the Velar leg comes back unsold (e.g. `jing=zest=dlmm=xyk=0`,
`velar=amount=1_000_000`, `unsold=400_000`), the subtraction
`0 − 400_000` underflows and the whole call aborts with a runtime
error instead of the intended `ERR_BELOW_FLOOR` accounting — rolling
back a sale that may have filled inside its floor, and leaving the
operator to guess a different split. DAO-only and retryable, hence
Low. Fix: clamp the non-Velar sold term at zero
(`sub-floor`-style) or track per-leg unsold.

## Coverage / honesty

First filed version, filed fast under the claim-first rule for this
audit series. All four contracts read in full; the book's
settle/finish/release and claim-many paths were traced action by
action (deposit/withdraw/move/claim/claim-many duplicates and
sold-out positions) and no new stuck-funds/exploit was found there
beyond the credited items above; dev-pay cap/vest/recipients and the
activation sequence check out apart from the credited unbound
principal. Repo tests/sims were not run for this version; traces are
exact arithmetic on the cited lines. Deeper verification (simnet
repro of F1, full invariant fuzz) will be added to this same report
before the deadline.

## Addendum (same day, after filing): dedup vs entries #2-#6 on this bounty

Entries filed minutes before ours were read after submission and are
credited, not claimed: #2 honest verification (no finding); #3 forced
claim crystallising the `S_next/SCALE_FACTOR` truncation in `gain-of`;
#4 permissionless `jing-place` floor ratchet + DIA staleness; #5 honest
verification placeholder; #6 (`mxy77f5m0d906a6c516d`) 73 donated sats
denying a fresh batch its patience window. F1 above overlaps #6's
family (window denial forcing floor liquidation) but is a distinct
mechanism and trace: #6 needs a direct sBTC donation to the vault
before funding; F1 needs no donation and no attacker funds at all —
ordinary rewards-treasury money (trace A: 800,000 sats joining an
elapsed window with 900,000 held; trace B: 400,000 sats under the
500,000 threshold joining a 100-sat-seeded window) is denied a maker
phase by the `MIN_RESTART_SATS` + `amount ≥ held` conjuncts in
`restarts-window` itself. If the poster treats the family as one
finding, #6 is first for the donation variant; F1's no-donation
traces stand as the general case. F2 (unguarded `sweep`) and F3
(split floor underflow) do not appear in entries #1-#6.
