# Meowth Bank Guide (for Server Owners)

This document explains Meowth Bank's fund model (deposits + lending + Meowth Pay), repayment and sanction mechanics, credit limit calculation, anti-abuse design, and every owner-facing config and tool.

## 1. What Meowth Bank is

Credit purchasing for the market: players borrow future money to spend now, injecting liquidity into the server economy — and giving owners a set of operating levers (rates, limits, sanctions are all configurable).

Three features revolve around the reserve pool:

| Feature | Entry | Money flow |
|---|---|---|
| Deposit/Withdraw (demand) | The "Deposit/Withdraw" button in Meowth Bank | Deposits fund the pool and earn daily interest; withdrawals leave the pool (interest included) |
| Emergency loan (Meowth's Help) | Counter loan inside Meowth Bank | Money leaves the pool into the player's wallet, repaid in installments |
| Meowth Pay (consumer credit) | The "Meowth Pay" button in Pokémon/item purchase dialogs | The reserve pool pays the seller directly; the buyer repays in installments |

Loans and Meowth Pay share one credit pool; deposits are independent of the credit limit.

**Deposit-only bank**: turn the master switch on and the two loan switches (Meowth's Help / Meowth Pay) off — borrowing is blocked, the Meowth Pay button disappears, deposits and withdrawals keep working.

## 2. Fund model: the reserve pool

- The reserve pool is the single gateway for all loan money (`FinanceState`, persisted across restarts)
- Lending / Meowth Pay → money leaves the pool (to the player/seller); principal and interest repayments return 100% to the pool
- **The pool may go negative** (= owner debt, shown as a red alert in the Admin Panel); owners never need to pre-fund it
- Bad-debt write-off does not move the pool (the money already left at lending time; the loss is already reflected)

## 3. Demand deposits

- Deposits go into the **reserve pool** (funding real lending) and earn a **daily interest rate** (default 0.0001 = 0.01% per day ≈ 3.65% per year, configurable)
- Interest = principal × daily rate × the actual deposit duration; it is **settled in real time on view/deposit/withdraw** (partial days are prorated), and deposit/withdraw operations book accrued interest into the principal
- Withdrawals are available anytime (interest included) back to the wallet; in item-currency mode any overflow goes to Pending Claims
- The deposit / withdraw screen now shows your **current balance** (on servers with the balance HUD off, there was no way to tell how much you had available); the daily rate is shown at its **actual precision** (`0.047619%` / `0.047%`, up to 6 decimals with trailing zeros trimmed)
- **Interest is paid from the reserve pool**: a negative pool (owner debt) still pays, with the red admin-panel alert visible
- Deposits don't touch the credit limit and have no attack surface (it's the player's own money)
- **With the master switch off, deposits are blocked but withdrawals always work** (players' money is never locked up)

### Deposit-rate guard (blocks "borrow-to-deposit" arbitrage)

Loans and deposits theoretically allow arbitrage: borrow, deposit into the bank, and farm the interest spread forever if it is positive. The guard clamps the deposit daily rate on config **load and save**, with the bound:

```
deposit daily rate cap = min( per-period fee × (periods + 1) ÷ (14 × periods) )   ← smallest over all loan plans
```

- This bound guarantees that under **any** repayment path (installment auto-deduct / early settle / repaying with own funds while the loan sits deposited the whole time), deposit interest income ≤ loan interest cost — arbitrage never pays
- Exceeding it auto-clamps and logs a warning (owners see the misconfigured value); if the owner sets loan fees to 0 (interest-free loans), the deposit rate is clamped to 0 too — free borrowing cannot coexist with deposit interest
- The default 0.0001 sits ~4.8× below the default plans' bound (3-period plan ≈ 0.000476), so normal tuning never hits the cap

### Net-deposit requirement (blocks "borrow-to-inflate-deposit" card qualification)

The Volt/Genesis card "deposit balance" requirement is judged by **net deposit**: net deposit = demand deposit balance − outstanding debt (bad-debt write-offs excluded). A player borrowing 50k and depositing it gains +50k deposit but +50k debt — net deposit unchanged, so borrowed money can't dress up assets to qualify. The apply screen's condition row shows the net value, making the rule transparent.

## 4. Loans and repayment

- Each loan splits into **3/6/12 installments, one every 7 days**, with fixed due dates (day 7/14/21… after borrowing — early repayment never postpones them)
- Interest = remaining principal × daily rate × days since last repayment (daily rate = per-period fee ÷ 7, snapshotted at creation; config changes don't affect existing loans)
- Each due installment is auto-deducted in full from the player's balance, keeping a **minimum balance** (`autoRepayMinBalance`) so wallets are never emptied; insufficient funds → overdue
- Players may repay one installment or settle early at any time (interest calculated to the day)
- A yellow reminder arrives one day before each installment is due

## 5. Three-tier overdue sanctions

| Overdue | Sanction | How it lifts |
|---|---|---|
| Any | Overdue status: new loans / Meowth Pay blocked, red notice | Catching up on installments restores it |
| ≥ 7 days | Market fees doubled (for the payer) | Drops back under 7 days |
| ≥ 14 days | Market trading frozen (reuses the ban system — blocks trading, never asset claims) | Repayment unfreezes automatically |
| ≥ 30 days | Written off as bad debt: principal unrecoverable, trading stays frozen, server owners get an alert | Owner intervention (see §9) |

- Sanctions recompute in real time after every repayment: one installment paid reduces overdue days by 7, downgrades apply immediately
- Bad-debt players stay frozen permanently. Owners have two levels of intervention: **unban only** (trading restored, borrowing still blocked) or **revoke the bad debt** (trading and borrowing fully restored)

## 6. Credit limit (credit-card model)

> [!NOTE]
> **The limit is calculated — nothing to configure by default**
>
> Each player's limit is derived from **your own server's trade volume** — on a busy server with high prices, limits rise on their own; on a young server, they stay low on their own. **Works out of the box, no formula to learn.**
>
> <small>Owners who want to fine-tune can use the table below — raise the cap for a large economy, or set the cooldown to `0` for instant credit growth.</small>

**Tunable parameters** (under the `finance` section of `config/cobblemarket.json`):

| Key | Default | Description |
|---|---|---|
| `creditLimit.recent30Weight` | `0.5` | Weight of the last-30-day volume |
| `creditLimit.historyWeight` | `0.1` | Weight of the all-time volume |
| `creditLimit.min` | `0` | Limit floor (a baseline every player gets) |
| `creditLimit.max` | `100000` | Limit ceiling (raise it for large economies) |
| `creditLimit.cooldownHours` | `24` | Credit-growth cooldown: trades don't count for N hours (set `0` to disable) |
| `tradePairWindowDays` | `30` | Anti-abuse: same-pair detection window in days |
| `tradePairMaxTrades` | `3` | Anti-abuse: same-pair trade cap within the window |
| `ipDebtLimit` | `100000` | Cap on total outstanding debt per IP (`0` = disabled) |

```
Credit base = max(last-30-day buying volume × 0.5 + all-time buying volume × 0.1, limit min)
Available limit = max(0, credit base − total outstanding debt), then clamped to limit max
```

- **Debt reduces the limit fully**: borrow 200, 800 remains; repayment restores it — the limit is a pool of spendable credit
- Volume counts the **buyer** side only (borrowing measures spending power)
- Three anti-abuse layers (snapshotted at trade time, silently excluded from the volume):
  1. Meowth Pay trades never count; buying trades never count while the buyer has any open loan (blocks borrow→buy→limit-up→borrow loops)
  2. Same-pair detection: once the same buyer-seller pair reaches the trade cap (default 3) within the window (default 30 days), their later trades don't count — **both the window and the cap are owner-configurable**
  3. Same IP on both sides (buyer is not a server owner) → the trade counts ×0.9
- **Credit growth cooldown** (default 24 hours, 0 = off): trades don't count toward the limit during the cooldown — the limit grows on a delay, closing the "farm-then-borrow-then-run" window for organized groups
- **Same-IP debt cap** (`ipDebtLimit`): total outstanding debt of every player who used this IP within 30 days, plus the new loan, must not exceed the cap — blocks alt-army borrowing (server owners exempt; 0 = disabled)
- **Per-trade counted cap** (`tradeCountedCap`, default 200,000, 0 = unlimited): caps how much a single trade can count toward the borrowing limit, preventing high-price wash trades from inflating credit. ⚠ Only affects the credit-limit formula — the card apply "spending" requirement and the ID Card "total volume" count raw buying volume, unaffected by the cap

## 7. Card system (Meowth·Volt Card / Meowth·Genesis Card)

High-limit credential items — holders get a **fixed borrowing limit** (independent of the trade-volume formula). The limit is bound to holder state, not the item, so cards duplicated by item bugs are worthless; dropped cards vanish instantly (no trading), and holders can re-obtain the card at Meowth Bank for a reissue fee.

### Meowth·Volt Card

- Limit `purpleCardCreditLimit` (default 1M); server-wide cap `purpleCardCount` (default 20, 0 = unlimited)
- How to get: the owner issues it via `/market card give <player>`; or, with self-apply enabled, players apply via the Volt Card icon on the left of Meowth Bank (the application fee goes to the reserve pool)
- Eight self-apply conditions (all configurable, 0 = not required): asset (cash balance) / RP balance (currently held RP) / spending (all-time buying volume, not truncated by the per-trade cap) / credit (credit base) / **net deposit** (demand deposit − outstanding debt, see §3) / Pokédex seen count (includes caught) / Pokédex caught count / clean record
- Fee discount: market fees are discounted by `purpleCardFeeDiscount` (listing/auction settlement/buy-order fees, stacks with overdue doubling, off by default)
- Shop discount: purchases in official shops (the main RP Shop / custom NPC shops) are discounted by `purpleCardShopDiscount` (off by default = no discount). ⚠ This is **separate from the fee discount above** — the fee discount covers player-to-player market fees (listing / auction settlement / buy orders), while this only applies to **item prices in official shops**; each custom shop can override it
- Card holders are exempt from the same-IP debt cap (alts can't hold cards: server-wide cap + eight conditions)

### Meowth·Genesis Card

- One tier above Volt: limit `blackCardCreditLimit` (default 5M); server cap `blackCardCount` (default 5)
- Hard apply requirement: **must already hold the Volt Card** + the conditions (same shape, configurable) + the application fee. ⚠ The old "credit requirement" has been **removed** — a holder's limit is fixed, so that condition was always either satisfied or never satisfiable; `blackCardApplyCredit` is ignored in old configs
- **Upgrade replacement**: obtaining the Genesis Card auto-removes the Volt Card qualification (no double slot); the Genesis Card's limit, fee discount and shop discount apply
- Everything else matches the Volt Card (drop-to-vanish / reissue fee / same-IP exemption)

### Owner tools

- `/market card give|revoke|list <player> [purple|black]`: issue/revoke/list (purple by default; revoke works for offline players)
- Card management: the **Finance Management screen → Cards** tab (requires the Finance node): every holder listed with a per-row revoke button
- Holder display panels (under each card in Meowth Bank, visible to everyone): the title shows holders/cap, and the panel lists holders (skin avatar + name, scrollable)

## 8. Configuration (editable in the in-game Server Config screen)

| Config | Default | Notes & advice |
|---|---|---|
| `finance.enabled` | **off** | Master switch. Lending affects economic safety — owners opt in explicitly. When off, new loans/Meowth Pay are blocked but existing loan state machines keep running (repayment/overdue/bad debt unaffected) |
| `cashLoanEnabled` | on | Cash loan (Meowth's Help) switch |
| `consumerLoanEnabled` | on | Meowth Pay switch; when off, purchase dialogs shrink and the button disappears |
| `loanPlans` | 3/6/12 periods, fees 0.5%/0.8%/1.2% | Installment plan array (periods + per-period fee, 7 days each); changes only affect new loans |
| Limit weight · last 30 days | 0.5 | Credit formula weight (see §6) |
| Limit weight · all-time | 0.1 | Credit formula weight |
| Limit min / max | 0 / 100000 | Min only backs players **without** debt (cold start); with debt the limit follows the raw formula |
| `autoRepayMinBalance` | 1000 | Minimum balance kept by auto-deduct (balance never drops below it). Note: below this value auto-deduct **won't run** (goes overdue) — small economies should lower it or set 0 |
| Deposit daily rate | 0.0001 | Daily interest rate for demand deposits (0.01%/day ≈ 3.65%/year); paid from the reserve pool. **Hard cap guard**: cannot exceed the cheapest loan plan's arbitrage bound (auto-clamped + logged, see §3) |
| Credit growth cooldown (hours) | 24 | Trades don't count toward the limit during this delay (0 = off) |
| Same-pair window (days) / cap (trades) | 30 / 3 | Anti-wash-trading window and cap (see §6) |
| `tradeCountedCap` | 200000 | Per-trade counted cap: caps how much a single trade can count toward the limit, preventing high-price wash trades (0 = unlimited); only affects the credit-limit formula, not the card apply "spending" requirement or the ID Card "total volume" |
| `ipDebtLimit` | 100000 | Same-IP debt cap (see §6). Recommended: 1–3× the limit max; raise it for dorm/cyber-café servers to avoid false positives; 0 = disabled |
| Overdue sanction days | 7 / 14 / 30 | Thresholds for fee doubling / freeze / bad debt |

> All finance configs hot-apply immediately (new loans use new config; existing loans keep their snapshotted rates). The only exception remains the currency backend (restart required, same as the market).

## 9. Owner tools

### Finance Management screen (six tabs)

The entry button in Meowth Bank (the two-card icon) now opens **Finance Management**:

| Tab | What it does |
|---|---|
| Loan Ban | Type a player name (with autocomplete) + duration + reason to add them to the list — listed players **cannot borrow** (⚠ deposits, withdrawals and **repayments keep working**); remove them on the same tab |
| Cards | Purple / black card holders with a per-row revoke button (everything the old card management screen did) |
| Card Ban | Ban a player from applying for the purple / black card (timed or permanent, with an optional reason) — blocked players cannot apply even when every condition is met, and the Apply button is greyed out with the reason; **revoking a card automatically adds** the player here (permanent by default, existing entries are not overwritten, and it can be lifted anytime); a player can have one entry per card |
| Credits | Look up a player and set their **borrowable limit** (see below) |
| Change Log | A ledger of card / loan-ban / credit-limit actions plus self-service card applications (who, when, to whom, what, and the previous value), written to its own CSV under `config/cobblemarket/finance/` — kept separate from the trading / loan / ban / permission ledgers; ⚠ starts recording with 1.2.2 |
| Top Limits | The **top 50 borrowable limits** server-wide (pulled when you open the tab, or via Refresh) — for **discovering** players with suspiciously high limits; each row also has a "set limit" button |

**The borrowable limit can be adjusted by hand** (it used to be computed from a formula only and never went down, not even on overdue loans):

- What gets stored is a correction **on top of** the formula, not a pinned number — **repayments and trade volume still move the limit afterwards**; that is exactly why a zeroed limit grows back
- **Card holders cannot be adjusted** (their limit comes from the card config); the button is greyed out for them
- The affected player **receives a notice** including your reason

- **All Loans** screen (Meowth Bank bottom-right, requires the Finance node): the server-wide loan ledger with each borrower's latest IP (alt spotting); a "Bad Debt" tab filters all bad debts; a "Revoke" button per bad-debt row (5-second cooldown confirmation dialog)
- **`/market loan clear <player>`**: the command twin of the revoke button
- **Admin Panel alert line**: current reserve pool + total bad debt; a negative pool (= owner debt) renders the whole line red
- **Audit ledgers**: `config/cobblemarket/credit/` contains `loan_records_<date>_<lang>.csv` and `repayment_records_<date>_<lang>.csv` — Chinese and English copies, split by day, append-only; repayments split principal/interest with method (manual/auto/early)
- **Automatic cleanup**: repaid loans are purged from state 90 days after settlement (the audit CSVs keep full history forever), preventing save bloat

## 10. FAQ

### A player has enough balance but auto-deduct doesn't run?

The `autoRepayMinBalance` floor: the balance after deduction must stay above it, so nothing is deducted when the balance is below the floor (goes overdue instead). Lower it or set 0 for small economies.

### A player borrowed once and can never borrow again?

Limit = credit base − full debt. Borrowing 100 immediately reduces the limit by 100 until repaid — the credit-card model by design. A configured limit min only backs players without debt.

### A player bought something but the limit didn't grow?

Three common causes: ① the trade is still inside the **credit growth cooldown** (default 24 hours, 0 = off); ② the same-seller pair already hit the **same-pair trade cap** (default 3); ③ the buyer has an open loan (buys never count while borrowing). Also, the limit min can swallow small increments.

### When is deposit interest settled?

In real time on view/deposit/withdraw (principal × daily rate × the actual deposit duration); deposit/withdraw operations book accrued interest into the principal. Partial days are prorated.

### Are same-IP players punished for each other?

`ipDebtLimit` aggregates the debt of every player who used that IP in the last 30 days. For dorm/cyber-café NAT sharing, raise the cap to 3× the limit max or set 0.

### What happens to a player after bad debt?

Trading is frozen and borrowing is permanently blocked. Owner intervention has two levels: unban via the ban screen (trading restored, borrowing still blocked), or revoke the bad debt (trading and borrowing fully restored; the audit ledger keeps a revoke event).

### After lowering a limit by hand, will it grow back?

Yes. The manual adjustment stores a correction on top of the formula, not a pinned number — repayments and a growing trade volume still move it. To stop someone from borrowing, use the Loan Ban list; stopping the limit from growing at all would be equivalent to banning their borrowing.

### Can players borrow, deposit, and farm interest?

No. The **deposit-rate guard** (see §3) hard-caps the deposit daily rate (auto-clamped + logged on load and save), so the interest spread of any borrow → deposit → repay combination is ≤ 0 — arbitrage never pays. The default 0.0001 sits 4.8× below the default plans' arbitrage bound.

### How is the card "deposit balance" requirement judged?

By **net deposit**: net deposit = demand deposit balance − outstanding debt (bad-debt write-offs excluded). Borrowing to inflate the deposit can't satisfy the requirement — the loan directly reduces the net deposit, and the apply screen shows the net value.

### How do I verify the system works?

- Borrow → yellow reminder one day before each due date → auto-deduct on the due date (sufficient balance) or red overdue notice (insufficient)
- Sanctions escalate at 7/14/30 days; repayment downgrades them in real time
- Check the reserve pool and bad-debt totals in the Admin Panel; reconcile via the audit CSVs

## 11. Safety and trust boundaries

- The reserve pool never creates money: lending leaves the pool, repayment returns to it, and bad debt only marks (the money already left)
- Bad debt = the owner takes the loss (money taken and never repaid); a negative pool = owner debt, red-alerted in the Admin Panel
- IP-based anti-abuse stops casual alts, not dedicated attackers behind proxies; the credit formula (new accounts have zero limit, volume-backed) + the credit growth cooldown + the sanction chain are the main defenses
- Organized wash-trading cash-outs are squeezed by three layers: volume cost (1 credit needs 2 of real trades), same-pair detection (raises the cost), and the growth cooldown (closes the quick in-and-out window) — patient long-term farming can't be fully sealed off, and the limit max is the owner's risk-exposure dial
- Turning the master switch off only blocks **new** lending — existing loans keep running, mirroring the market switch philosophy ("block new trades, never lock up assets")

---

Related docs: [Commands](/en/commands) · [Configuration](/en/config) · [Permission Nodes](/en/permission) · [Currency](/en/currency) · [Custom NPC Shops](/en/custom-shops) · [Meowth Bank](/en/meowth-bank) · [Ban Management](/en/moderation) · [Save Data Locations](/en/save-data)
