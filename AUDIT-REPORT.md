# Final audit CCIP-028 (PR #14) — ccd015 book, dev pay, ccd016 vault, activation

Commit tested: `bd92d95` (branch `test/pr14-edge-sims`, the commit the bounty
names). Read first: `SPEC-ccd015-pool-book.md`,
`README-review-pr14-settle-finish.md`, then all four in-scope contracts.
Evidence: exact call traces with numbers below (no on-chain transactions).
First filed 2026-12-22 as entry #7 (`mxy77gbq5442dc0ab043`); this is the
deepened version of the same report, updated after a full re-read of all
four contracts and a dedup re-check against all 8 submissions then on the
bounty. Coverage stated honestly at the end.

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

Dedup re-check (deepening, all 8 submissions on this bounty):
#1 Twin Cypher (dev-pay undeployed at activation; DIA split fallback
allowance); #2 honest verification, no finding; #3 forced claim
crystallising the `S_next/SCALE_FACTOR` truncation in `gain-of`;
#4 permissionless `jing-place` floor ratchet + DIA staleness;
#5 honest verification placeholder, no finding;
#6 `mxy77f5m0d906a6c516d` (filed 04:23:00.730Z, 1.5 s before ours)
73 donated sats denying a fresh batch its patience window;
#7 ours; #8 `mxy7b4v06c3b42a19ed3` (filed after ours) P-floor
truncation leaving >= 1 MIA in a 0-seller pool, lifting the uniform
price and stranding STX — credited here, not claimed, and it does not
overlap F1/F2/F3. F2 and F3 appear in none of entries #1-#8.
F1 overlaps #6's family (window denial forcing floor liquidation);
the exact relationship is stated under F1, with #6 credited first for
the donation variant. If the poster treats the family as one finding,
#6 wins it; F1's no-donation traces are the general case.

## F1 (Medium): new sBTC joining an elapsed/near-end vault window skips the maker phase entirely and is immediately liquidatable at the −1% floor by anyone

`ccd016-swap-vault-mia-v2.clar`: `fund-from-treasury` L296-315,
`restarts-window` L347-363, `MIN_RESTART_SATS = 500_000` L68,
`router-swap` L520-531 (permissionless once `window-elapsed`),
`floor-of` L1042-1044 (mid × (1 − slippage-bps); activation sets
slippage to 100 bps, i.e. a −1% floor; maker ask is mid + 1 bp, so
floor-vs-maker is a 101 bp gap).

A funding only (re)opens the patience/maker window when the vault is
empty (`held <= ROUTER_SLACK_SATS = 72` and nothing on the market), no
batch clock is set, or `restarts-window` holds:
`(elapsed AND held <= 72) OR (amount >= 500_000 AND amount >= held)`,
where `held` is wallet + Jing market sBTC (live + parked + pending).
Equivalently, apart from the empty/no-clock cases, a restart needs
`amount >= max(500_000, held)` or an elapsed dust-only vault. Two
reachable states break the stated intent ("a real batch never joins a
window a dust seed opened", L302-303; maker-first patience phase):

Trace A (elapsed window, large top-up, no donation, no attacker
funds): batch clock at H, window 288 blocks (activation value). At
H+288 the window has elapsed with 900,000 sats still unsold
(`held = 900_000`, wallet or resting; if resting, anyone first calls
the permissionless `jing-reclaim`). The rewards treasury receives
800,000 new sats — ordinary rewards income, 47% of the resulting
1,700,000-sat batch; anyone calls `fund-from-treasury`. `is-empty`
is false (900,000 > 72), `batch-start` is some, and
`restarts-window(800_000)` is false: elapsed but `held > 72`, and
although `800_000 >= 500_000`, `800_000 < held = 900_000`. So
`can-open-window = false`, the clock stays elapsed, `jing-place`
reverts `ERR_WINDOW_CLOSED`, and the fresh 800,000 sats never rest
on the Jing book as a maker peg. In the very next block (subject to
the 1-block router cooldown) anyone may call `router-swap` and sell
a full 1,000,000-sat chunk (old + new money together, fungible) down
to the floor `mid x 0.99`; the remaining 700,000 follows a cooldown
later, also at the floor. The new money's maker phase is zero
blocks. Loss bound versus a maker fill at mid + 1 bp: 101 bp of the
new money's value, i.e. ~8,080 sats worth of STX on this trace,
captured by whichever taker/AMM leg fills at the floor. No
privileged call is needed: funding, reclaim and `router-swap` are
all permissionless, so the timing can be chosen by the party who
profits from the floor fill.

Trace B (dust seed, sub-threshold real batch): 100 sats land in the
rewards treasury and are funded at H, opening the window
(`held = 100 > 72`, so `is-empty` is false from then on; 100 sats is
also under the Jing market's 1,000-sat minimum, so the seed itself
can never rest). At H+287 a real 400,000-sat reward arrives — 99.975%
of the resulting batch — and is funded: `restarts-window(400_000)`
is false because `400_000 < 500_000`, even though the new money is
4,000x what the window was opened for. The 400,000 sats get at most
one block of maker phase, then the same permissionless floor
liquidation as trace A (bound ~4,040 sats worth of STX). The
500,000-sat absolute threshold is what fails here: the guard compares
the new amount with `held` only above the threshold, so any real
batch under 500,000 sats inherits whatever clock a >72-sat seed
started, and any batch smaller than the leftovers inherits an
already-elapsed clock.

Relation to entry #6 (credited first for its variant): #6 donates
73 sats to push `held` over the slack (or 2 sats to tip
`amount < held`) so an attacker's transfer denies the window. F1
needs no donation and no attacker funds at all: the same
`MIN_RESTART_SATS` + `amount >= held` conjuncts deny the window to
ordinary treasury money in traces A and B. This is also not the
known dust-seed case the comment cites (handled by `is-empty` when
`held <= 72`); it is the converse: real new money, comparable to or
far larger than what is held, denied a maker window.

Fix: restart the window whenever the new money dominates what the
clock was opened for, without the absolute floor — e.g.
`restarts-window` := `(elapsed AND held <= ROUTER_SLACK_SATS) OR
(amount > held)` (trace A: 800,000 < 900,000 still joins, so if the
intent is that *any* material top-up after elapsed gets a maker
phase, use `(elapsed AND amount > ROUTER_SLACK_SATS) OR
(amount >= 500_000 AND amount > held)` and state the chosen policy
in the spec). At minimum, drop `MIN_RESTART_SATS` when `held` is
dust (trace B) and restart on elapsed top-ups above slack (trace A).
Tracking accounted batch sats instead of raw balance (entry #6's
fix) does not by itself fix traces A/B, where every sat is accounted.

## F2 (Low, privileged): vault `sweep` has no retired/empty guard — it drains a live batch and the book's STX proceeds to the rewards treasury

`ccd016…clar:957-990` (`sweep`). The comment scopes it to a retired
vault keeping "its dust (<= ROUTER_SLACK_SATS sBTC) and the Pyth fee
reserve (STX), and nothing else can move them", and the contract
header states "STX can only reach the ccd015 book". The code checks
only `is-dao-or-extension` (any base-dao extension, not just the
DAO) and then transfers the vault's *entire* sBTC balance and
*entire* STX balance to `REWARDS_TREASURY`. It does not check
`is-empty`, does not check or clear `batch-start`, and does not
reclaim a resting Jing position.

Trace: mid-batch, wallet holds 900,000 unsold sats and 2,500 STX of
sale proceeds awaiting `fuel-fair-book` (activation pyth-fee-budget
is 0, so the whole 2,500 STX is book-bound). A DAO/extension call to
`sweep` moves both balances to the rewards treasury. Afterwards
`fuel-fair-book` reverts `ERR_NO_FUNDS`; the sBTC can be re-pulled
by `fund-from-treasury` (and, the vault then being empty, that fund
opens a fresh window), but no function in any in-scope contract
pulls STX from the rewards treasury to the book — `fuel-fair-book`
reads only the vault's own balance, and activation disabled ccd013,
the old rewards-treasury redemption path. That epoch's clear is
starved of the 2,500 STX until governance moves it by some
out-of-scope route. Second trace: with 900,000 sats resting on Jing
and only STX in the wallet, `sweep` moves the STX and leaves the
resting position and the batch clock untouched, so the "retired"
vault is not actually retired and a later reclaim + sweep is still
needed. Honest severity Low: it needs a DAO/extension call path,
the funds land in the DAO's own treasury (not stolen), and the
extension-wide gate itself was already reported in mxv3m06w — this
is the specific unguarded drain the sweep comment says should not
exist. Fix: assert `is-empty` and no live batch clock (or cap both
transfers at `ROUTER_SLACK_SATS` / `pyth-fee-budget`) in `sweep`,
and clear the clock when it does run.

## F3 (Low, DAO-only): `router-swap-split` floor check subtracts total unsold from the non-Velar legs — underflow abort, and an over-demanding floor when the Velar leg is the unsold part

`ccd016…clar:648-656`: the post-swap floor assert computes
`floor-out (- (+ jing zest dlmm xyk) (get unsold result)) limit`
plus `floor-out velar velar-limit`. `unsold` is the router's total
unsold across all legs, Velar included; the vault does not know
which leg it came from. `velar-limit` (mid x 0.994) is above `limit`
(mid x 0.99). The DIA variant does not have this bug: it checks
`floor-out (- amount unsold) limit` on the whole sale.

Trace 1 (underflow): non-Velar legs zero, `velar = amount =
1_000_000`, Velar fills 600,000 and returns `unsold = 400_000`. The
assert evaluates `(- 0 400_000)`, which underflows and aborts the
whole call with a runtime error instead of the intended
`ERR_BELOW_FLOOR` accounting — rolling back a sale that filled
inside its floor (600,000 sats at or above the Velar limit), and
leaving the operator to guess a different split. The cooldown stamp
rolls back with the transaction, so it is retryable; DAO-only,
hence Low.

Trace 2 (over-demand, no underflow): `jing+zest+dlmm+xyk = 600_000`
all fill at exactly `limit`; `velar = 400_000` fills nothing,
`unsold = 400_000`. With mid = 10,100,000,000 (so `limit =
9_999_000_000`, `velar-limit = 10_039_400_000`, and
`floor-out(x, p) = x*p/10^10`): actual `out = floor-out(600_000,
limit) = 599_940` uSTX, exactly in-floor for what sold. The assert
demands `floor-out(600_000-400_000, limit) + floor-out(400_000,
velar-limit) = 199_980 + 401_576 = 601_556` uSTX — 1,616 uSTX more
than the in-floor fill produced — so the call aborts
`ERR_BELOW_FLOOR` and the good fill is rolled back. The demanded
amount is right in sats (`amount - unsold`) but priced as if the
unsold sats had been the cheap-limit legs and the full Velar leg
had sold at the higher Velar limit.

Fix: clamp the non-Velar sold term at zero (`sub-floor`-style) for
trace 1, and for trace 2 either track per-leg unsold or price the
whole sold amount at `limit` and add only the Velar premium on the
Velar sats actually sold.

## Deepening sweep — no further unclaimed finding

All four contracts were re-read in full for this version, hunting
specifically for stuck funds / exploit / always-fails states not in
entries #1-#8, mxv3m06w, or the not-paid list. Checked and found
clean (apart from the credited items and F1-F3): book
settle/finish/release ordering on deposit/withdraw/move/claim and
claim-many duplicates (single release, rebased snapshot makes a
duplicate claim pay 0), seller counting on join/leave/sold-out
top-up in the same vs a different pool, `leave` crumb return to
budget and `total-spent-ustx`, clear find-level/fill-step budget
bound (`spent <= budget`, per-pool floor), dev-pay cap arithmetic
in `clear` (`to-dev = min(acquired, 20M - min(bought, 20M))`),
pay-devs half/rest split and vest gate, activation atomicity
(every step `try!`, unpause last, re-execution blocked by
`par-scaled != 0`; the unchecked dev-pay principal is entry #1),
vault destinations (sBTC only to rewards treasury, STX only to the
book — except `sweep`, F2), router cooldown stamp rollback on
abort, `close-batch` dust reclaim, and the setter caps. The
emergency DIA/native price path (`get-no-pyth-price`, native limit
= native price / 2) was read but not claimed: whether that halves a
mid or a band edge depends on the external RFQ contract's
`get-native-price` semantics, which are out of scope and were not
verified here. No new stuck-funds/exploit/error beyond F1-F3 and
the credited findings was confirmed; nothing is claimed on
suspicion.

## Coverage / honesty

First filed fast under the claim-first rule for this audit series;
this deepened version re-read all four contracts in full at
`bd92d95`, re-checked dedup against all 8 submissions on the bounty,
expanded the F1/F2/F3 traces with exact numbers, and swept for
additional findings as described above. Repo tests/sims were not
run for either version; evidence is exact arithmetic on the cited
lines, which the bounty accepts as an alternative to a failing
test/sim. No on-chain transactions were made.
