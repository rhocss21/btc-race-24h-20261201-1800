# Evidence — btc-race-24h-20261201-1800

Two-mode BTC trading bot. Competition: $100 pot, 50 paid places, 1st $20.
Dev window 2026-11-30T18:00Z–2026-12-01T18:00Z (1,440 1-min bars).
Race live 3 Dec 01:15 WIB – 4 Dec 01:15 WIB. Anchor (captured by
`makefun init` in the build session before any entry code was written):

`makefun anchor 39d02cd11a38dc4e11db1aa9608f837234aa3e19 round 34450356`

## 1. The dev window (what is being optimised)

- 1,440 bars, 0 gaps, single depth hop. First close raw `'5877782422'`
  ($58,777.82), first bar t `1796061660000`. Last close $60,463.23
  (+286.7 bps; buy-and-hold gross +$28.67, net +$25.26).
- 240-bar blocks: B0 +28.3 / B1 +71.0 / B2 +174.3 / B3 +87.2 / B4 −53.6 /
  B5 −13.1 bps. First half +274.7 bps, second half +10.6 bps — strongly
  up, front-loaded. 145 flat bars. Depth (close) median ~$958k
  (min ~$542k, max ~$1.12M). Bars sha256 `9241ee54…c4628c64`.
- Overlap: this window = the 4h kit `btc-race-4h-20261201-1000` dev window
  shifted +480 bars (8h); our B0–B3 = its B2–B5 (960 common bars, all
  closes identical). Among the six race-validation windows, only
  W29∩OLD0200 overlap (1,032 bars, ~17.2h); NEW is fully independent of
  OLD0200/W23/W17/W18/W29. So five independent regimes among the six.
  Field numbers are therefore reported with and without the overlapping
  blocks/windows (§4).
- Dev board (1,438 ranked, ~02:45 WIB 2 Dec): top 1–9 ALL at a displayed
  $142.00 (422 trades, maxDD 0.23%, 2x-fees $112.00). #10 $141, #50 $139,
  #100 $110, #500 $33.30, #1000 $23.80. Top 5 = exact-DP dev + thin
  single-mechanism causal race engine.

## 2. Simulator verification (trust basis for every race-mode number)

An exact-integer simulator was rebuilt from the kit harness source
(`sim/bars/engine.ts`) and verified against official `grade-local` to
the cent before any race-mode number was trusted:

| check | sim | official grade-local |
|---|---|---|
| B&H, NEW kit | +$25.255323, fees $0.810267, 1 trade, maxDD 1.9393% | identical (action_log `3bc83002…`) |
| Old 24h bot, OLD0200 kit, dev | +$76.357079, fees $17.325354, 368 trades | identical (action_log `e1007ae6…`) |
| Old 24h bot, OLD0200 kit, dev, 2x fees | +$58.663130, 367 trades, 1 `insufficient_position` rejection at bar 1166 | identical |
| Old 24h bot, OLD0200 kit, race | +$17.926414, 2 trades, maxDD 1.005% | +$17.93 |
| Old 24h bot, W23 / W17 / W18 / W29, race | +$18.384364 / +$18.429786 / +$18.389713 / +$17.926414 | identical to the cent where graded |
| Old 24h bot, NEW kit, race | −$4.107274, 2 trades, maxDD 1.493% | −$4.107274 |

The simulator was re-verified end-to-end after its last edit
(`verify_sim.py`, all rows above reproduce). The real `main.ts` was
then driven over stdin/stdout against the same exact fill model on all
six windows and matched the simulator to the cent on every window
(§3.2, §4), and official `grade-local` confirmed dev on the NEW kit and
race mode on the 20261130-0200 kit (§3.3, §4).

## 3. Dev mode — exact-DP schedule

### 3.1 Method

Dynamic program over position levels on the published dev bars, using
the harness's EXACT integer fill model. Each buy's notional is inverted
from the fill-bar open and depth (closed-form estimate + binary-search
fix-up, verified against `buy_fill`/`sell_fill` on random samples) so
the filled qty lands exactly on the target level. Feasibility = buy
notional ≤ cash; sells respect the $1 min notional at the decision
close (emptying exempt). One order per decision bar; flatten at the
last close vs `c_depth`. Then hill-climbed on the exact simulator with
a target-tracking bot objective (moves: single-bar level bumps of
±1,041 and ±2,083 raw units, exact local PnL-delta evaluation).

Grid refinement (all 422 entries, 215 buys / 207 sells):

| level step | DP PnL | hill-climb |
|---|---|---|
| $2.46 (4,166 raw) | $141.417679 | — |
| $1.23 (2,083 raw) | $141.480784 | $141.482059 (+$0.0013) |
| $0.61 (1,041 raw) | $141.537264 | **$141.537265** (+$0.000001) |

The hill-climb finds essentially nothing at either grid: the DP is at a
local optimum. Schedule bars 17..1424; min buy notional $3.02, max
$924.54 (both well inside the $1–$1,000 band).

### 3.2 Mirror-simulation of the shipped schedule

- PnL **+$141.537265** (DP = sim, to the cent), 422 trades, fees
  $28.317424, maxDD 0.2298%, 0 rejected.
- 2x-fees replay: **+$112.114656**, 420 trades, 2 rejections (bar 949
  `insufficient_position`, bar 1360 `below_min_notional`) — the clamp
  artifact of replaying 1x-sized orders against a 2x-fee account, the
  same mechanism the official 2x regrade uses.

### 3.3 Official grade-local (the authority)

```
$ node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process --worktree
status    finished
net PnL   141.537265 USDC  (return 0.141537265)
trading   422 trades over 1 symbols, win rate 1.000000000,
          max drawdown 0.002297625, exposure 0.450034337,
          sharpe 0.179446658, 0 rejected
fees      28.317424 USDC; at 2x fees net PnL 112.114656 USDC
guardrails met (trades ok, symbols ok, drawdown ok)
action_log_sha256 4cb647a28f9df13a7d4ef353e88cd911986bbb3f7ad45a345572e97b7a0df761
result_sha256     4a9599f8ad139ca8028414cab857318deffd14e47641e8cdad3b008b4587b3c5
L1 regrade        reproduced byte for byte
```

Run twice: byte-identical `action_log_sha256` and `result_sha256`
(deterministic). **Dev gate cleared: $141.537265 > $0** — the actual dev
gate is net PnL > $0 (competition.yaml:24,193); $141.50 was our internal
target, cleared by $0.037. (An earlier draft of this file wrongly called
$141.50 the gate; corrected in the fix build, §10.)
The board's top-9 display of $142.00 (422 trades, maxDD 0.23%,
2x-fees $112.00) is the board's three-significant-figure rounding; this
schedule reproduces that signature exactly (422 trades, maxDD 0.2298%,
2x $112.11), so it sits at the displayed ceiling.

## 4. Race mode — validation on six 24h windows

Shipped core: dip82 vs SMA120 / TP200 / trail130 / stop120, all-in,
max 4 entries, 60-bar cooldown in bar indices, no entries after bar
1380, compliance $105 buy if no core fill by bar 1350, DD 15% exit
(hedge). Windows: NEW (this kit), OLD0200 (`btc-race-24h-20261130-0200`
kit), W23 (`20261123-0511`), W17 (`20261117-0603`), W18
(`20261118-1444`), W29 (`btc-race-4h-20261129-1500`).

Per-window race-mode PnL (exact simulator; the REAL `main.ts` driven
over stdin/stdout matches to the cent on all six, and official
`grade-local` on the 20261130-0200 kit confirms OLD0200 at +$17.926414,
2 trades, 0 rejected, byte-identical regrade):

| window | PnL | trades | fees | maxDD | entry fill bar → exit fill bar |
|---|---|---|---|---|---|
| NEW | −$3.37 | 1 | $0.80 | 1.42% | buy 1202 @ $60,537.80 → held to flatten |
| OLD0200 | +$17.93 | 2 | $0.81 | 1.01% | buy 635 → sell 1013 |
| W23 | +$18.38 | 2 | $0.81 | 0.23% | buy 1292 @ $60,436.82 → sell 1331 @ $61,597.20 (TP200) |
| W17 | +$18.43 | 3 | $1.62 | 0.79% | buy 371 → sell 515; re-buy 1097 (flattened −$0.14) |
| W18 | +$18.39 | 2 | $0.81 | 0.68% | buy 120 → sell 508 |
| W29 | +$17.93 | 2 | $0.81 | 1.01% | buy 1043 → sell (TP200) |

Mean **+$14.61**, worst **−$3.37**, 5/6 windows positive, maxDD
≤ 1.50% everywhere. The DD exit never fires in-sample; the hard stop
never binds in-sample (stop 100–200 are identical); the compliance
entry never fires in-sample (the core always fills first).

NEW trade anatomy (the only losing window): the dip fires at bars
1201–1239; the buy fills at bar 1202 @ $60,537.80 (qty 1,651,199).
The price peaks near $61,070 (+88 bps), pulls back ~125 bps from the
peak, then recovers to the $60,463 flatten. With trail 120 the pullback
trips the trailing stop at bar 1277 @ $60,337.44 (−$4.11); with trail
130 the position rides through the pullback to the flatten (−$3.37).

### 4.1 Plateau neighbours (dip × TP × trail, core frozen)

| variant | mean | worst | NEW | OLD0200 | W23 | W17 | W18 | W29 |
|---|---|---|---|---|---|---|---|---|
| **dip82 / TP200 / tr130 (shipped)** | **+14.61** | **−3.37** | −3.37 | +17.93 | +18.38 | +18.43 | +18.39 | +17.93 |
| dip82 / TP200 / tr120 | +14.49 | −4.11 | −4.11 | +17.93 | +18.38 | +18.43 | +18.39 | +17.93 |
| dip82 / TP200 / tr140–200 | +14.61 | −3.37 | −3.37 | +17.93 | +18.38 | +18.43 | +18.39 | +17.93 |
| dip82 / TP180 / tr120 | +13.45 | −4.11 | −4.11 | +16.62 | +18.38 | +17.12 | +18.39 | +16.62 |
| dip82 / TP190 / tr130 | +13.84 | −4.11 | −4.11 | +16.62 | +18.38 | +17.12 | +18.39 | +16.62 |
| dip82 / TP210 / tr130 | +13.67 | −4.11 | −4.11 | +20.21 | +8.89 | +18.43 | +18.39 | +20.21 |
| dip82 / TP220 / tr120 | +11.68 | −4.11 | −4.11 | +20.21 | +8.89 | +18.43 | +18.39 | +20.21 |
| dip75 / TP200 / tr120 | +8.63 | −10.26 | −7.44 | +17.93 | +15.24 | −10.26 | +18.39 | +17.93 |
| dip90 / TP200 / tr120 | +8.53 | −4.11 | −4.11 | +17.93 | −0.33 | +1.39 | +18.39 | +17.93 |
| dip82 / TP200 / tr130, no DD exit | +14.61 | −3.37 | −3.37 | +17.93 | +18.38 | +18.43 | +18.39 | +17.93 |

dip82 is the plateau centre (dip75 and dip90 both lose ~$6 of mean);
TP200 is the peak (TP190/210 both lose ~$0.8–0.9 of mean). Trail
130–200 are identical in-sample; 120 is $0.74 worse on NEW alone (the
pullback from the peak reached 120 bps but not 130), so 130 is shipped
as the low edge of that plateau. The 120-vs-130 difference is a single
NEW pullback measurement and most field metrics tie between them — but
not all: the with-twins mean rank differs, 4.33 for trail 130 vs 4.50
for trail 120 (§4.3). Trail 130 is kept: Hermes agrees it is acceptable
to keep, and its advantage is unproven (a single NEW pullback
measurement); reverting to 120 is a one-constant change if the reviewer
disagrees.
The DD exit is a pure hedge in-sample (identical numbers on/off).

### 4.2 Late-entry analysis

The core's dip fires late on two windows: NEW (bars 1201–1239) and W23
(bar 1292, which won +$18.38). Tested, with the core frozen:

| variant | mean | worst | NEW | W23 | verdict |
|---|---|---|---|---|---|
| L0 baseline (no late rule) | +14.49 | −4.11 | −4.11 | +18.38 | — |
| L1 late TP150 (fill bar ≥1200) | +13.79 | −4.11 | −4.11 | +14.18 | — |
| L2 late TP120 | +13.20 | −4.11 | −4.11 | +10.26 | — |
| **L3 late TP150 + trail80** | **+14.61** | **+0.78** | **+0.78** | **+14.18** | **rejected: P(top-5) drops 0.83→0.67** |
| L4 no entries after bar 1200 | +12.11 | 0.00 | 0.00 (0 trades) | 0.00 (0 trades) | **rejected: fails the ≥1-trade guardrail on NEW** (and the compliance entry is unreachable once the last-entry cutoff passes) and forfeits the W23 +$18.38 win |
| L5 no entries after bar 1300 | +14.49 | −4.11 | −4.11 | +18.38 | no-op (both dips are before 1300) |
| L6 late size 50% | +13.50 | −1.48 | −1.48 | +9.79 | — |
| L7 late size 50% + TP150 | +13.15 | −1.48 | −1.48 | +7.28 | — |
| L8 TP150 from bar 1100 | +13.79 | −4.11 | −4.11 | +14.18 | same as L1 |

L3 looks attractive on worst-window (+$0.78, 6/6 positive) but it is
two trades pulling in opposite directions (NEW +$4.89, W23 −$4.20):
it ties the baseline on P(1st) and LOSES a top-5 on W23 (P(top-5)
0.67 vs 0.83), so it is not shipped. L4 is a guardrail failure, not a
tuning choice. Late entries are kept as-is: W23 proves a late dip can
win +$18.38.

### 4.3 M1 field simulation — P(1st) on one unseen day

18-member proxy field: the shipped core and its variants (H0, H0-tr130,
L3, L3-tr130, H10/H20/H35/H50 @ bar 60), B&H@0, Holder50@30,
Holder100@60, EMA60-rider, EMA-cross, Momentum@24, Reversion30,
Breakout120, Dip75, Dip90. Win = top PnL on that window (ties split);
rank = 1 + # strictly better. The dip-core twins (H0/tr130/L3/Dip75/
Dip90) coincide on most windows, so P(1st) is reported both with the
twins splitting the win and standalone (each candidate vs the 10
non-candidate members + itself).

ALL6 (NEW, OLD0200, W23, W17, W18, W29) — with twins:

| member | mean | worst | nPos | P(1st) | mean rank | P(top-5) |
|---|---|---|---|---|---|---|
| B&H@0 | +5.08 | −31.63 | 4/6 | 0.17 | 8.83 | 0.33 |
| Holder100@60 | +7.01 | −17.81 | 3/6 | 0.17 | 9.33 | 0.33 |
| CAND-L3 | +14.61 | +0.78 | 6/6 | 0.12 | 4.17 | 0.67 |
| CAND-L3-tr130 | +14.61 | +0.78 | 6/6 | 0.12 | 4.17 | 0.67 |
| **CAND-H0-tr130 (shipped)** | **+14.61** | **−3.37** | **5/6** | **0.12** | **4.33** | **0.67** |
| CAND-H0 | +14.49 | −4.11 | 5/6 | 0.12 | 4.50 | 0.67 |
| CAND-H20@60 | +13.86 | +4.24 | 6/6 | 0.00 | 7.33 | 0.00 |
| CAND-H10@60 | +14.23 | +0.12 | 6/6 | 0.00 | 7.50 | 0.17 |
| CAND-H35@60 | +13.10 | +6.87 | 6/6 | 0.00 | 7.67 | 0.17 |
| CAND-H50@60 | +11.88 | +1.55 | 6/6 | 0.00 | 7.83 | 0.33 |
| EMA-cross / EMA60-rider | −92.15 / −99.30 | −131.75 / −157.31 | 0/6 | 0.00 | 17.33 / 17.67 | 0.00 |

NO-NEW (OLD0200, W23, W17, W18, W29): shipped +18.21 mean, worst
+17.93, P(1st) 0.15, mean rank 2.60, P(top-5) 0.80. IND5 (NEW, OLD0200,
W23, W17, W18 — drops W29, the OLD0200 duplicate): shipped +13.95
mean, worst −3.37, P(1st) 0.12, mean rank 5.00, P(top-5) 0.60. IND4
(OLD0200, W23, W17, W18 — the four independent old windows): shipped
+18.28 mean, worst +17.93, P(1st) 0.15, mean rank 3.00, P(top-5) 0.75.

Standalone P(1st) (candidate vs the 10 non-candidates + itself):
shipped **0.333**, mean rank 2.67, P(top-5) 0.83 — it wins W17
outright and ties Dip75/Dip90 on OLD0200/W18/W29. L3 also 0.333 but
P(top-5) 0.67. H10/H20/H35/H50: 0.167 each (their only win is W17 in a
field without the 0% core — in the real race the 0% dip bots are
present, so the head-to-head 0.00 is the honest number for them).

Where the shipped core loses: NEW goes to Holder100@60 (+$33.41) and
W23 goes to B&H@0 (+$32.17) — on strongly-up windows the holders win;
the dip core wins the other four. The EMA riders/cross lose
−$35..−$157 per window (fee/impact churn) and are not credible
opponents; the field is won or lost against the holders and the other
dip bots.

## 5. Holder ablation (predeclared rule, core frozen)

Rule declared BEFORE running it: ship a holder weight only if it
improves worst-window AND mean AND P(1st) vs the proxy field. Holder
design (corrected during this build): a SEPARATE sleeve bought at bar
60 ("dip-or-60" — the dip cannot precede bar 60 since SMA120 needs 120
closes), held to the flatten; the core's exits sell the core qty only.
An earlier mirror folded the holder into the core position and
liquidated it at the first core exit — that design is strictly worse
and was discarded; the separate-sleeve numbers below reproduce the
24h-20261130 build's ablation table to within ±$0.30 (bar-30 entry)
to ±$0.86 (bar-60 entry) mean absolute deviation, confirming the
design matches.

| holder | NEW | OLD0200 | W23 | W17 | W18 | W29 | mean | worst | nPos | P(1st) ALL6 |
|---|---|---|---|---|---|---|---|---|---|---|
| **H0 (shipped)** | **−3.37** | **+17.93** | **+18.38** | **+18.43** | **+18.39** | **+17.93** | **+14.61** | **−3.37** | **5/6** | **0.12 (0.333 standalone)** |
| H10@60 | +0.12 | +16.22 | +20.10 | +16.69 | +15.23 | +17.02 | +14.23 | +0.12 | 6/6 | 0.00 |
| H20@60 | +4.24 | +14.38 | +21.72 | +14.86 | +11.96 | +15.99 | +13.86 | +4.24 | 6/6 | 0.00 |
| H35@60 | +10.22 | +11.40 | +23.95 | +11.94 | +6.87 | +14.23 | +13.10 | +6.87 | 6/6 | 0.00 |
| H50@60 | +15.96 | +7.49 | +25.94 | +8.80 | +1.55 | +11.56 | +11.88 | +1.55 | 6/6 | 0.00 |

The holder improves the worst window (NEW: +$4.24 at 20% vs −$3.37
at 0%) and makes 6/6 windows positive, but it WORSENS the mean
(+$14.61 → +$13.86 at 20%) and has P(1st) 0.00 in every field set —
it never wins a window, and on the five non-NEW windows it trails the
0% core by $3–9 each. By the predeclared rule (all three must improve)
it is NOT shipped. The holder only helps on the single strongly-up
window — and there it still trails every credible holder opponent
(B&H +$25.26, Holder100@60 +$33.41). The sleeve is pure dilution of
the core everywhere else.

## 6. Falsification

- **Delete-core** (dip disabled, compliance-only): NEW −$0.44 /
  OLD0200 −$1.81 / W23 −$0.33 / W17 −$0.33 / W18 −$1.53 / W29 −$0.13.
  Every window collapses to ~$0 or a small loss. The core does all the
  work; the compliance buy alone is not a strategy.
- **Delete-sleeve** (core-only, no compliance): identical to the
  baseline on all six windows (the compliance entry never fires when
  the core fills first). Its value is only on no-dip windows: on the
  flat window below, core-only scores 0 trades and FAILS the
  ≥1-trade guardrail, while the shipped bot scores 1 trade and passes.
  The interplay is stated plainly: the compliance entry is insurance,
  not alpha.
- **Delete-best-window** (drop W17, the best): mean +$14.61 → +$13.85.
  The result does not hinge on one window.
- **Delete-best-trade**: each window's PnL is essentially ONE round
  trip (a single dip entry that takes profit at +200 bps). Delete that
  trade and the window falls to ~$0 (W17: −$0.14). Single-trade
  fragility — see §7.
- **Flat window, REAL bot** (1,440 constant $60,000 bars, depth ~$650k):
  1 trade (compliance buy fills at bar 1351), PnL −$0.16, maxDD
  0.016%, 0 rejected. Guardrails pass (≥1 trade, DD ≤25%). The −$0.16
  is the compliance friction on a no-dip day. (An earlier test run fed
  depth 650,000 instead of 650,000,000,000 — a $0.65 pool — and every
  compliance buy was correctly rejected with `max_slippage`; the
  corrected depth passes.)
- **2x-fees stress** (race mode, trail130): NEW −$4.17 / OLD0200
  +$17.11 / W23 +$17.57 / W17 +$16.80 / W18 +$17.58 / W29 +$17.11
  (mean +$13.55, 5/6 positive, 0 rejected). Doubling the fees costs
  ~$0.80–1.60 per window and changes no verdict.
- **Half-depth stress** (all depths halved, impact ~2x): NEW −$5.65 /
  OLD0200 +$17.10 / W23 +$6.41 / W17 +$13.69 / W18 +$2.96 / W29
  +$17.10 (mean +$8.60, 5/6 positive, 0 rejected). W23's TP200 no
  longer fills at half depth (the entry price is worse), so it is held
  to the flatten; the core is depth-sensitive but does not break.
- **Synthetic crash, REAL bot** (flat $60k, dip entry at bar 121,
  single-bar gap to $50,000 at bar 300): PnL −$161.46, 2 trades,
  maxDD 16.15%, 0 rejected. The 15% drawdown exit fires on the gap bar
  and the bot does not re-enter. A follow-up window (gap, then a fresh
  dip at bar 500) also gives 2 trades — proving the exit was the
  terminal DD exit, not the core stop (a core stop would have allowed
  re-entry after the 60-bar cooldown). Honest limit: the DD exit fires
  only on a single-bar gap of >15% from the peak (the hard stop fires
  first on any slower fall, since it sits 120 bps below entry while the
  DD exit sits 15% below the peak); on the gap window it costs the exit
  fee and does not improve the PnL versus holding a flat $50k (the
  price stabilises). Its value is the terminal no-re-entry block, not
  the exit price.
- **Synthetic slow bleed, REAL bot** (dip entry, then a slow −4% fall
  over 60 bars): PnL −$19.38, 3 trades, maxDD 1.94%. The hard stop
  fires at −120 bps, the bot re-enters after the cooldown on the next
  dip, and the second position is held to the flatten. The stop works
  as designed on a slow fall.

## 7. Honest limits

- Every validation window's race PnL is essentially ONE trade. The
  claim of a repeatable edge is INCONCLUSIVE in the strict sense; what
  survives is "deep-dip + take-profit ride was profitable on five of
  six observed windows, in a plateau, with downside limited — not
  guaranteed — by the stop (closes-only observation, next-open fills,
  gaps can exceed it) and max drawdown under 1.5% on those windows
  (empirical, not a proof)". The race window is unseen; this entry can
  lose money on it.
- The trail-130 choice rests on a single NEW pullback measurement
  (the pullback from the peak reached 120 bps but not 130); most field
  metrics tie between trail 120 and 130–200, but the with-twins mean
  rank differs (4.33 for trail 130 vs 4.50 for trail 120) — its
  advantage is unproven and it is kept on Hermes's agreement, not on
  evidence of superiority.
- The L3 late-exit improvement (+$0.78 worst window) is two trades
  pulling in opposite directions and was rejected on P(top-5).
- The DD exit's incremental value over the hard stop is nil in the
  harness's close-observed model except for the terminal no-re-entry
  block on a gap; it is carried as a hedge, not as alpha.
- The dev schedule is optimal only for the published dev window. It
  clears the dev gate; it says nothing about the race window.

## 8. Gate verdict

- (a) grade-local 2x (--driver process) IDENTICAL: dev net PnL
  **+$141.537265 > $0** (the actual dev gate; $141.50 was our internal
  target, cleared by $0.037), 422 trades, 0 rejected, deterministic
  byte-identical action log on two runs; 2x-fees +$112.114656. **PASS.**
- (b) M1 numbers: §4.3 — shipped P(1st) 0.333 standalone (0.12 with
  dip-core twins), mean rank 2.67, P(top-5) 0.83; mean +$14.61, worst
  −$3.37, 5/6 positive. **PASS.**
- (c) Flat window passes guardrails with the REAL bot: 1 trade,
  DD 0.016%. **PASS.**
- (d) DD ≤25% and ≥1 trade on every race-mode window: maxDD ≤1.50%,
  1–3 trades per window. **PASS.**

## 9. Files

- `main.ts` — the bot (Node 22, erasable TypeScript; full rewrite in
  the build session, plus the Hermes-review fix build, §10). sha256
  `b3e124dead0cba75d686f7fead040220488ef3dee5685c4a2ea18bf618d6ec7d`
  (commit `b493324`).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's
  `sdk/makefun-bars.ts`. sha256
  `9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8`.
- `LICENSE` — MIT.
- `README.md` — summary.
- `.makefun/owner.json` — `{"wallet":"dfibnb4UntDoLnm8yCbRuCW6RLRjw9ndFMQZFez2qnH"}`.

Work files (simulator, DP, hill-climb, sweeps, field sim, driver):
`/tmp/btc1800/work/` — ephemeral, may vanish on VM restart; the repo
plus this file are the durable record. Fix-build work files
(`fix_verify.py`, `verify3.log`, `grade-fix-1.log`, `grade-fix-2.log`,
old-code comparison dir `/tmp/btc1800/fix/old/`): `/tmp/btc1800/fix/`.

## 10. Fix build — Hermes code-review fixes (2 Dec ~04:35 WIB)

Fix anchor (captured by `makefun init` in this fix session before any
entry code was edited):

`makefun anchor fa3e1e433da7720be8873636a2b6d1a9088f11ab round 34451037`

### 10.1 What changed (main.ts, commit `b493324`; dev path untouched)

- **FIX 1 — HIGH, compliance starvation.** `onBatch` sets
  `coreBuyRejected` when a `core` buy fill is REJECTED (status !=
  'filled'). In `raceOrders`' flat branch, once that flag is set and
  entries == 0 and the compliance buy has not filled, the $105
  compliance buy is emitted BEFORE the dip check from bar 1350 — the
  dip must not starve it once a rejection has proven the all-cash
  order unfillable. Last-chance recovery: the compliance buy is still
  allowed up to bar 1385 (`LAST_ENTRY_BAR + 5`); a buy decided there
  fills at bar+1, still inside the 1440-bar window. The dip/core entry
  cutoff at 1380 is NOT extended.
- **FIX 2 — MEDIUM, drawdown latch.** `onBatch` (race mode only)
  latches `ddDone` on ANY 15% peak-to-trough equity breach
  (`eq * 10000 <= ddPeak * (10000 - 1500)` after the `ddPeak` update),
  whatever the position — including a breach realised through a normal
  stop/TP/trail exit while flat (the flat branch's `if (ddDone) return
  []` then blocks all re-entry). In `raceOrders`' holding branch the
  drawdown exit now fires whenever `ddDone` is latched AND `coreQty >
  0` — the old `!ddDone` guard was replaced (`ddDone || breach`), since
  with the onBatch latch that guard would have prevented the exit sell
  from ever firing after the latch. A rejected exit is retried on later
  bars (pending clears on rejection; the latched condition re-fires).
  The exit stays terminal: no re-entry once latched.
- **FIX 3 — LOW, final-batch exit.** `raceOrders` returns `[]` at the
  top when `barIdx >= 1439` — an order decided there has no next open
  and is rejected `after_end`. `devOrders` untouched (schedule ends at
  bar 1424).
- **NO CHANGE (deliberate) — Hermes finding 3.** Dev recovery ends at
  the last scheduled event (bar 1424); a rejected final scheduled sell
  is never retried. Documented limitation, 0 rejected in-sample.
- **Doc corrections.** (a) main.ts header: "holds it to the end" was
  misleading — the compliance position is held to the flatten UNLESS a
  normal exit (TP / trail / stop / DD) fires first. (b) This file: the
  dev gate is net PnL > $0 (competition.yaml:24,193); $141.50 was our
  internal target, not the gate (§3.3, §8(a) corrected). (c) §4.1/§7:
  "all field metrics tie" (trail 120 vs 130) was too broad — the
  with-twins mean rank differs, 4.33 (trail 130) vs 4.50 (trail 120).
  Trail 130 is KEPT: Hermes agrees it is acceptable to keep, and its
  advantage is unproven.

### 10.2 Per-fix firing in-sample (all must be no-op — all are)

- FIX 1: `coreBuyRejected` is never set on any validation window (the
  core always fills before bar 1350; first fills at bars 120–1292; 0
  rejected on all six windows).
- FIX 2: the latch never fires in-sample (maxDD ≤ 1.50% << 15% on all
  six windows).
- FIX 3: no validation window emits an order at bar 1439 in the first
  place — `replies[1439] == []` on all six windows, the flat window,
  every synthetic window, and the 2x-fees replay. The guard is a no-op
  in-sample.

### 10.3 Re-verification (REAL main.ts via stdin/stdout driver, exact fill model)

**(a) Official grade-local TWICE (--driver process, new kit), commit
`b493324`: net PnL +$141.537265 EXACT on both runs, 422 trades, win
rate 1.000, maxDD 0.2297625%, fees $28.317424, 2x-fees +$112.114656,
0 rejected, action_log_sha256
`4cb647a28f9df13a7d4ef353e88cd911986bbb3f7ad45a345572e97b7a0df761`
(byte-identical to the pre-fix grade), L1 regrade reproduced byte for
byte. `result_sha256 2966ccd21662c5fe2271d5a409b0487dca18429d339bce4272d07f6bd8e68d28`
differs from the pre-fix `0c637751…` only because it embeds the new
commit hash; the action log is the determinism proof. Dev path
untouched, as required — nothing moved.**

**(b) REAL bot, all six race windows** (NEW with first-bar t +1ms so the
dev fingerprint fails, prices identical):

| window | PnL | trades | fees | maxDD | first fill | rejected | orders@1439 |
|---|---|---|---|---|---|---|---|
| NEW | −$3.373018 | 1 | $0.798811 | 1.4205% | 1202 | [] | [] |
| OLD0200 | +$17.926414 | 2 | $0.807334 | 1.0049% | 635 | [] | [] |
| W23 | +$18.384364 | 2 | $0.807517 | 0.2330% | 1292 | [] | [] |
| W17 | +$18.429786 | 3 | $1.622554 | 0.7943% | 371 | [] | [] |
| W18 | +$18.389713 | 2 | $0.807519 | 0.6753% | 120 | [] | [] |
| W29 | +$17.926414 | 2 | $0.807334 | 1.0049% | 1043 | [] | [] |

All six match the §7 table to the cent. Nothing moved.

**(c) Flat window, REAL bot** (1440 × $60,000, depth $650k): 1 trade,
PnL −$0.160267, fees $0.083953, maxDD 0.0160%, first fill bar 1351,
0 rejected. Guardrails pass.

**(d) Synthetic crash + flat-realised breach, REAL bot.** Crash (flat
$60k, dip bar 120 → buy fills 121, single-bar gap to $50,000 at bar
300, flat $50k, ramp back to $60k, fresh dip at bar 840): PnL
−$170.006191, 2 trades, maxDD 17.0006%, 0 rejected. The DD exit is
decided on the gap bar (bar 300) and the bot does not re-enter at 840
— the FIX 2 latch+guard interaction works (the exit still fires after
the latch is set in `onBatch`). (PnL differs from the build's −$161.46
because this is a fresh construction — entry fill $60,104, gap at bar
300 — the assertions, not the number, are what is carried over.)
Flat-realised breach, two-leg construction (leg 1: buy 121, stop
decided 200 fills 201 @ $54,500, equity ~$906, DD 9.4% — no latch;
leg 2: re-buy 262 @ ~$54,587, stop decided 339 @ $53,900, fills 340 at
the $49,000 open — inside the 10% slippage band — realising equity
~$812, DD 18.7% vs peak WHILE FLAT): NEW 4 trades, PnL
−$189.815618, maxDD 18.9816%, 0 rejected, NO orders at bar 400 or 840
— the latch blocks re-entry after a breach realised through a normal
stop exit. OLD code (HEAD `c1032bbd…`): 6 trades, PnL −$192.798811 —
it re-buys at bar 400 and its own DD exit ejects the position at bar
401, then stays terminal. Honest record: the first two attempts at
this probe were invalid and are discarded — (i) a gap placed at the
fill bar's open got the stop sell rejected with `max_slippage`, so
both codes took the DD-exit path; (ii) a range bug left bars 261–338
at $60,000, so no leg-2 dip fired and the latch never engaged. The
two-leg construction above is the valid one.

**(e) Synthetic slow bleed, REAL bot** (dip bar 120, slow −4% fall over
bars 121–180, gap up to $61,000 at 181, fresh dip bar 500): PnL
−$19.686704, 3 trades, maxDD 1.9687%, 0 rejected. Stop fires (sell
decided bar 137) and the re-buy is decided exactly at bar 500 — FIX 2
did not latch `ddDone` on the −1.2% stop. (Fresh construction; the
build's bleed gave −$19.38 with the same 3-trade shape.)

**(f) Starvation probe, REAL bot (synthetic thin-depth windows, not
market windows).** Depth $9,000: the exact fill model prices an
all-cash $1,000 buy at $65,566 — REJECTED against the 10% slippage cap
($64,900) — while the $105 compliance buy fills at $59,700 with no
trail fire. STARVE-A (persistent dip from bar 1350): NEW decides the
compliance buy at bar 1351, filled 1352 — 1 trade, PnL −$2.516072, 1
rejection (core @1350). OLD: 31 core buys decided 1350–1380, ALL
rejected, 0 trades, compliance never attempted — the starvation is
real and the fix removes it. STARVE-B (last-chance; depth $0.65
through bar 1382, recovering to $9,000 at 1383 — fills use the FILL
bar's depth): NEW decides the compliance buy at bars 1381 AND 1382
(both past the 1380 dip/core cutoff), filled 1383 — 1 trade, PnL
−$2.516072, 32 rejections. OLD: 0 trades, 31 rejections, nothing
after 1380. STARVE-C (1385 bound; depth $0.65 through 1389,
recovering at 1390): NEW 0 trades, 36 rejections (core 1350 +
compliance 1351–1385), NO orders at bar 1386 or later — the
last-chance window closes at 1385 even after depth recovers.

**(g) 2x-fees race-mode replay on NEW:** PnL −$4.169575, 1 trade,
0 rejected — matches the coordinator's pre-fix −$4.169575 exactly. No
regression.

**Nothing moved or failed.** Every gate number is identical to the
pre-fix build to the cent; every synthetic probe behaves as specified,
with the old code run alongside where the probe distinguishes old/new
behaviour ((d2), (f-A), (f-B)).
