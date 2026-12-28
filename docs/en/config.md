# Configuration

## The config file

Path: `config/cobblemarket.json` (generated on first launch)

**Two ways to edit it:**

1. **In-game (recommended)** — the **Server Config** screen at the bottom of the Admin Panel (**server owners only**) covers fees, limits, durations and switches. Settings are split into per-feature sub-screens: **Pokémon Market / Item Market / Auction House / Buy Orders / Meowth Bank / RP System / Spectate** (the main screen keeps only the hover stats toggle, the ID Card background, the showcase cooldown and the photo showcase cooldown). The Pokémon and Item Market sub-screens both show the same "listing duration / pending-claims retention" values — editing either one changes both
2. **Edit the file directly** — then run `/market reload` to apply changes without a restart

> ⚠ **Currency settings (the `currency` block) are read only at server startup.** After changing them you must restart; `/market reload` will not apply them (it tells you so when it detects a change).

> The `_comments` block in the file holds a bilingual description for every setting. Keep it or delete it — either way works.

## Currency

| Field | Default | Description |
|---|---|---|
| `currency.cobblemonEconomy` | auto | Prefer Cobblemon Economy's currency API. **Fabric only** — no NeoForge build, so this switch is always ignored on NeoForge |
| `currency.cobecoCurrency` | `POKE` | Cobblemon Economy settlement currency: `POKE`=PokeDollars, `PCO`=PokeCoins (either `PCO` or `PokeCoins`, case-insensitive) |
| `currency.cobbledollars` | auto | Use CobbleDollars (ignored when `cobblemonEconomy=true`) |
| `currency.impactor` | `false` | Direct Impactor integration (works on both loaders). Lower priority than the two above, and **not** auto-detected on fresh installs — set it to `true` explicitly |
| `currency.item` | `minecraft:diamond` | Currency item ID (used when all three above are false) |

Priority: **Cobblemon Economy → CobbleDollars → Impactor → item currency**. Installing one of those mods enables it automatically on a fresh install.

Full details, including how the market cooperates with each currency mod, are in [Currency](/en/currency).

## RP (premium currency)

RP is an optional premium currency. The **master switch is on by default for new installs** (upgrades keep the old value), and the main RP Shop has its own switch that defaults to off. Full guide: [RP System](/en/points).

| Key | Default | Description |
|---|---|---|
| `pointsEnabled` | `true` | RP master switch. While off, the RP button is hidden from price-setting screens and RP cannot be used outside the RP Shop. ⚠ Upgrades keep the old value |
| `pointsMainShopEnabled` | `false` | **Main RP Shop switch** (the shop owners stock and players buy from with RP). When off, the shop entry is greyed out with a click message; **custom NPC shops are completely unaffected**. ⚠ When an old config lacks this key it **follows `pointsEnabled`**, so upgrading does not change existing RP servers |
| `pointsMarketEnabled` | `false` | Player-to-player RP trading. While off, RP currency buttons are greyed out and the server refuses RP listings; top-ups / RP Shop / balance display are unaffected |
| `rpAsQuestCurrency` | `false` | Delegate give/take: player-ops (level 2+) can also grant / take RP, for quest rewards. ⚠ Turning it on accepts any player-op granting RP |
| `pointsRewardsEnabled` | `false` | Datapack reward rules master switch. ⚠ If you sell RP for real money, enabling it hands RP out automatically; a modpack's own rules still stay off until you enable this |
| `pointsPokemonListingFeePercent` | `0` | RP Pokémon listing fee (%). Keep at 0 if RP is bought with real money |
| `pointsItemListingFeePercent` | `0` | RP item listing fee (%) |
| `pointsAuctionFeePercent` | `0` | RP auction fee (%) |
| `pointsBuyOrderFeePercent` | `0` | RP buy-order fee (%) |
| `pointsExternalSecret` | empty | HMAC secret for external signed codes. **Empty = external codes disabled**; server-side only — never in a client, log or public repo |
| `pointsExternalMaxDays` | `365` | Maximum validity for external codes in days; codes valid for longer are rejected |
| `pointsShopEnabled` | `false` | In-game top-up switch (personal payment QR mode; needs `pointsEnabled`) |
| `pointsShopPayQrImage` | empty | Payment QR image file name (under `config/cobblemarket/qr/`); empty = the buy-RP path is closed |
| `pointsShopDefaultIcon` | empty | Global default coupon image for tiers (under `config/cobblemarket/icons/`); empty = built-in image |
| `pointsShopOrderTimeoutMinutes` | `15` | Minutes before an unpaid order expires and is voided |
| `pointsShopTiers` | `[]` | Top-up tiers (empty = the buy-RP path is closed); each tier needs positive `name` / `price` / `points` |
| `pointsShopCurrencyLabel` | empty | Display unit for tier prices (e.g. `USD`); **no conversion is done** — empty shows the number only |
| `pointsRankingExportMinutes` | `5` | Balance-ranking export interval in minutes (1–1440); only changed entries are written, and `/market points update` forces a refresh (command blocks work) |

> Most RP settings can be edited under **Server Config → RP Config** (the four switches, the four fee rates, payment QR / coupon image / timeout / unit and tiers); `pointsExternalSecret` / `pointsExternalMaxDays` / `pointsRankingExportMinutes` are **file-only** and take effect on `/market reload`.

## Permission (Server Owners)

| Field | Default | Description |
|---|---|---|
| `serverOwners` | `[]` | Server owner list (UUID array) — owners hold every admin permission and are the only ones who can edit the server config or grant permission nodes to others. ⚠ **Hand-edited only** (there is no command entry point); how to fill it in and how to find your UUID are covered in [Permission Nodes](/en/permission) |

> ⚠ An **empty list means nobody has admin access** (secure default) — the startup log prints how many owners were loaded so you can confirm it took

## Market

| Field | Default | Description |
|---|---|---|
| `marketEnabled` | `true` | Market master switch. When off, every buy / sell / auction / buy-order action is blocked, while claiming assets still works |
| `pokemonMarketEnabled` | `true` | Pokémon Market switch. Off = fully disabled (no listing / buying, and existing entries are untradeable); delisting, claiming pending items and collecting balance keep working |
| `itemMarketEnabled` | `true` | Item Market switch, same semantics as above |
| `auctionEnabled` | `true` | Auction House switch. Off hides both the Pokémon and Items tabs |
| `auctionPokemonEnabled` | `true` | Pokémon category switch for auctions (always off while the master switch is off) |
| `auctionItemEnabled` | `true` | Item category switch for auctions (always off while the master switch is off) |
| `buyOrderEnabled` | `true` | Buy Orders switch |
| `buyOrderPokemonEnabled` | `true` | Pokémon category switch for buy orders (always off while the master switch is off) |
| `buyOrderItemEnabled` | `true` | Item category switch for buy orders (always off while the master switch is off) |
| `pokemonListingFeePercent` | `5.0` | Pokémon listing fee percentage (`0` = no fee) |
| `itemListingFeePercent` | `5.0` | Item listing fee percentage (`0` = no fee) |
| `maxPokemonListingsPerPlayer` | `0` | Max active Pokémon listings per player (`0` = unlimited) |
| `maxItemListingsPerPlayer` | `0` | Max active item listings per player (`0` = unlimited) |
| `listingDurationDays` | `14` | Days before a listing expires |
| `pendingReturnRetentionDays` | `30` | Days to keep unclaimed returns. **Overdue unclaimed returns are permanently deleted with no refund** (`0` = keep forever) |
| `shareEnabled` | `true` | Master switch for player showcases (**config file only**): when off, "Showcase to chat" no longer works |
| `photoEnabled` | `true` | Photo sharing switch: when off, players can still take photos, preview, name them and pick a location, but "Send to chat" is unavailable (the server also rejects uploads). Also toggleable on the in-game Server Config main screen |
| `photoCaptureEnabled` | `true` | **Camera / album master switch**: when off, the camera and album buttons disappear from Quick Actions (the entry vanishes entirely) and the server rejects photo uploads; `photoEnabled` remains the sub-switch for "Send to chat". Also toggleable on the in-game Server Config main screen |
| `teleportEnabled` | `true` | **Teleport switch**: when off, the Teleport button disappears from Quick Actions and the server rejects every teleport request (opening, using, requesting, reviewing, editing, deleting). Also toggleable on the in-game Server Config main screen |
| `shareCooldownSeconds` | `10` | Showcase / tip cooldown in seconds (1–3600): the wait between two showcases (or photo tips) by the same player, shared by Pokémon / ID card / item showcases and photo tips. ⚠ Too small a value floods server chat |
| `photoCooldownSeconds` | `60` | Photo showcase cooldown in seconds (1–3600): the wait between two photo showcases (send to chat) by the same player; independent of `shareCooldownSeconds` (the two do not block each other). Also editable in the in-game Server Config main screen |
| `idCardBackground` | blank | Market ID Card background image file name: put the image into `config/cobblemarket/idcard/` (plain file name, no path); blank = the mod's built-in image. PNG only, max 1MB and max 2048×2048; applies after `/market reload` |
| `hoverStatsChart` | `false` | Show a stats chart in hover tooltips: when on, Pokémon hover windows draw a stat hexagon (same values as the in-game summary, including fused Pokémon); only hover tooltips are affected — purchase / bid / detail dialogs are not. ⚠ When on, the server calculates stats for every hover info, which may add load when many players hover frequently; when off it costs nothing. Also toggleable on the in-game Server Config main screen (asking for confirmation when enabling) |
| `peekDisabledDimensions` | `[]` | Spectate mode · blocked dimensions (empty = no restriction): the whole spectating feature is disabled in the listed dimensions — you cannot start spectating when the target or you yourself are in one; an active session ends and restores you as soon as the target (no follow) or the spectator enters one. Useful to keep modded game-mode dimensions (battle-royale arena, nightmare dream, …) from clashing with spectating; values are world ids (e.g. `cobblezone:arena`). A multi-select is available in the in-game Server Config → Spectate Config |

> ⚠ `shareCooldownSeconds`, `photoCooldownSeconds`, `idCardBackground` and `photoEnabled` can also be edited in the in-game Server Config screen; `shareEnabled` is config-file only for now.

## Auctions

| Field | Default | Description |
|---|---|---|
| `auctionFeePercent` | `5.0` | Fee percentage charged on the final price (`0` = no fee) |
| `auctionDurationOptions` | `[720, 1440, 2880, 4320]` | Duration options **in minutes** (defaults = 12h / 24h / 48h / 72h); each tier is clamped to 5–10080 minutes (5 min – 7 days), deduplicated and sorted on save, up to 8 tiers |
| `auctionMinBidIncrement` | `100` | Default minimum bid increment (sellers may override per auction; blank uses this) |
| `auctionAntiSnipeSeconds` | `120` | Anti-snipe: a bid within this window of the end extends the end time to this many seconds (`0` = off) |
| `maxAuctionsPerPlayer` | `3` | Max concurrent auctions per player, **Pokémon and items combined** (`0` = unlimited). Keep this small on crowded servers |

## Buy Orders

| Field | Default | Description |
|---|---|---|
| `buyOrderFeePercent` | `5.0` | Fee percentage **paid by the buyer (the order creator)** — "highest unit price × quantity + estimated fee" is frozen when posting, the fee is charged at the actual trade price, the deliverer receives the full amount, and the over-frozen difference is refunded to the buyer (`0` = no fee). ⚠ Orders created before this update still deduct it from the deliverer |
| `buyOrderExpiryDays` | `3` | Days before an order expires; it closes automatically and refunds the frozen money |
| `maxBuyOrdersPerPlayer` | `5` | Max concurrent Buy Orders per player, Pokémon and items combined (`0` = unlimited) |

## Egg trading

| Field | Default | Description |
|---|---|---|
| `eggTradingEnabled` | `false` | Egg trading switch (the in-game toggle is under **Server Config → Pokémon Market**). ⚠ Eggs travel the item path and **skip the Pokémon blacklist**; with egg encryption off, some mods can reveal the Pokémon inside, letting players pick eggs before hatching. Evaluate the risk before enabling |

## Finance (Meowth Bank)

Off as a whole by default. Enabling it involves lending and the server economy — **please read [Meowth Bank](/en/meowth-bank) in full first**.

| Field | Default | Description |
|---|---|---|
| `finance.enabled` | `false` | Master switch. When off, new loans and credit payments are blocked while existing loans keep running (repayment / overdue / bad debt unaffected) |
| `finance.cashLoanEnabled` | `true` | Cash loans (players borrow directly at the counter) |
| `finance.consumerLoanEnabled` | `true` | Consumer credit ("Meowth Pay" when purchasing) |
| `finance.loanPlans` | 3 / 6 / 12 periods | Installment plans: `periods` (7 days each) and `feeRate` per period (`0.005` = 0.5%) |
| `finance.creditLimit` | see below | Credit-limit formula weights and bounds — see [Meowth Bank](/en/meowth-bank) |
| `finance.dailyDepositRate` | `0.0001` | Daily interest on demand deposits (`0.0001` = 0.01% per day ≈ 3.65% per year), **accrued by actual deposit time and prorated for partial days**. ⚠ Guarded against arbitrage: values above the safe bound are auto-clamped and logged, and all fee-free loan plans clamp it to 0 |
| `finance.autoRepayMinBalance` | `1000` | Balance kept during automatic collection; any shortfall moves the loan into overdue |
| `finance.ipDebtLimit` | `100000` | Cap on total outstanding debt per IP (blocks alt-account funnelling; server owners exempt; `0` = disabled) |
| `finance.tradePairWindowDays` | `30` | Same-pair detection window in days (anti wash-trading) |
| `finance.tradePairMaxTrades` | `3` | Same-pair trade cap |
| `finance.tradeCountedCap` | `200000` | Per-trade credit cap (`0` = unlimited): caps how much a single trade can count toward the borrowing limit, preventing high-price wash trades from inflating credit. ⚠ Only affects the credit-limit formula — not the card apply "spending" requirement or the ID Card "total volume" |
| `finance.overdueDays` | 7 / 14 / 30 | Three overdue tiers: `feeDouble` (fees double) / `freeze` (trading frozen) / `badDebt` (written off) |
| `finance.purpleCard*` | — | Issue cap, credit line, self-apply switch, eight application conditions, application / reissue fees and fee discount for the Meowth·Volt Card. **13 settings in total** |
| `finance.purpleCardApplyPoints` | `0` | Volt Card apply condition · RP balance: the player's current RP balance must reach this value to apply (`0` = not required) |
| `finance.blackCard*` | — | The same set for the Meowth·Genesis Card. **12 settings in total**; holding a Volt Card is a hard requirement. ⚠ The old `blackCardApplyCredit` (credit requirement) has been removed — a holder's limit is fixed, so that condition was always either satisfied or never satisfiable; the key is ignored in old config files |
| `finance.blackCardApplyPoints` | `0` | Genesis Card apply condition · RP balance: the player's current RP balance must reach this value to apply (`0` = not required) |

> The card settings are numerous and interlocking (application conditions, the net-deposit requirement, fee discounts stacking with overdue doubling). See [Meowth Bank](/en/meowth-bank) for the full explanation.

## Hot reload

```bash
/market reload
```

Applies config file changes **without a restart**. Exceptions:

- The `currency` block requires a server restart
- The `finance` block is startup-level: a reload only diffs it and does not apply it, so restart after changes

---

Related docs: [Commands](/en/commands) · [Configuration](/en/config) · [Permission Nodes](/en/permission) · [Currency](/en/currency) · [Custom NPC Shops](/en/custom-shops) · [Meowth Bank](/en/meowth-bank) · [Ban Management](/en/moderation) · [Save Data Locations](/en/save-data)
