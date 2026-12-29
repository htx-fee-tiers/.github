HTX's entry-level fees are easy to state: **0.20% maker and taker on spot**, **0.02% maker / 0.06% taker on USDT-margined perpetual futures**, and 0.02% / 0.05% on coin-margined futures. Turn on the HTX token deduction and spot drops 25% to **0.15%**, while futures drop 5% to 0.019% / 0.057%. The real questions are what the twelve Prime tiers actually require, where the discount applies, and which costs the fee table doesn't show. This article covers all of it, based on HTX's official fee page and rate data checked as recently as November 2026.

> **Quick verdict:** if you trade casually on HTX, two moves cut most of your cost. Enable the HTX fee deduction (spot 0.20% → 0.15%) and qualify for Prime 1, which needs only $30,000 of 30-day spot volume, $5,000 in account assets, or about $1,000 held in HTX. Prime 1 plus the deduction puts spot Taker at 0.1275%. Futures traders already pay competitive entry rates. 👉 [Create your HTX account with the referral code so trading-fee rebates apply from your first trade](https://www.htx.com/invite/en-us/1f?invite_code=m96vd223)

<img width="2766" height="1295" alt="image" src="https://github.com/user-attachments/assets/fda08df0-3df7-4257-9618-852db507b3e2" />

## The full Prime tier fee ladder

HTX's VIP program runs from Prime 0 (everyone) to Prime 11. Your tier is recalculated every day at 00:00 GMT+8, and the same tier sets both spot and futures rates. Here are the published rates:

| Tier | Spot Maker / Taker | Spot with HTX deduction | USDT-M futures Maker / Taker |
| --- | --- | --- | --- |
| Prime 0 | 0.20% / 0.20% | 0.15% / 0.15% | 0.020% / 0.060% |
| Prime 1 | 0.16% / 0.17% | 0.12% / 0.1275% | 0.018% / 0.055% |
| Prime 2 | 0.14% / 0.15% | 0.105% / 0.1125% | 0.016% / 0.050% |
| Prime 3 | 0.10% / 0.10% | 0.075% / 0.075% | 0.014% / 0.045% |
| Prime 4 | 0.08% / 0.10% | 0.06% / 0.075% | 0.012% / 0.040% |
| Prime 5 | 0.06% / 0.09% | 0.045% / 0.0675% | 0.010% / 0.038% |
| Prime 6 | 0.05% / 0.07% | 0.0375% / 0.0525% | — |
| Prime 7 | 0.04% / 0.05% | 0.03% / 0.0375% | — |
| Prime 8 | 0.03% / 0.035% | 0.0225% / 0.02625% | 0.002% / 0.030% |
| Prime 9 | 0.0224% / 0.0318% | 0.0168% / 0.02385% | — |
| Prime 10 | 0.0168% / 0.0268% | 0.0126% / 0.0201% | — |
| Prime 11 | 0.0126% / 0.0218% | 0.00945% / 0.01635% | — |

Coin-margined futures follow their own, slightly cheaper schedule (0.02% / 0.05% at Prime 0), charged in the contract's coin. HTX's TradFi contracts (stocks, forex, commodities) sit in a separate fee group that matches regular futures through Prime 4 and diverges from Prime 5.

## How to qualify for each tier

You reach a tier by meeting **any one** of the conditions, measured in USDT:

| Tier | 30-day spot volume | 30-day futures volume | Yesterday's assets | Yesterday's HTX holdings |
| --- | --- | --- | --- | --- |
| Prime 1 | ≥ 30,000 | ≥ 300,000 | ≥ 5,000 | ≥ 1,000 |
| Prime 2 | ≥ 120,000 | ≥ 5,000,000 | ≥ 20,000 | ≥ 4,000 |
| Prime 3 | ≥ 600,000 | ≥ 10,000,000 | ≥ 60,000 | ≥ 12,000 |
| Prime 4 | ≥ 3,000,000 | ≥ 20,000,000 | ≥ 100,000 | ≥ 20,000 |
| Prime 5 | ≥ 12,000,000 | ≥ 100,000,000 | ≥ 150,000 | ≥ 30,000 |
| Prime 8 | ≥ 160,000,000 | ≥ 600,000,000 | ≥ 1,200,000 | ≥ 240,000 |

Qualifications for tiers 6, 7 and 9–11 weren't published on the pages I could verify; the fee page lists their rates but you'd need to check the in-app upgrade table for the exact thresholds.

Three details worth knowing about how assets are counted:

- **HTX tokens count at 1.5× market value.** Hold $1,000 worth of HTX and it counts as $1,500 toward your asset snapshot. This makes the HTX-holdings route the cheapest way into Prime 1.
- **Assets are snapshotted at random times each day and averaged**, so a one-day balance spike won't hold a tier. Assets borrowed through margin loans or lent out don't count.
- **Sub-accounts inherit the main account's tier.** The main account's level combines the 30-day volume of all main and sub-accounts.

One catch that applies to a specific group: under HTX's referral rules, accounts that signed up through an invite code can only climb to **Prime 8**. Going higher means contacting an account manager, and once you do, the platform stops paying your trading rebates. If the rebate matters to you, Prime 8 is your practical ceiling.

## How the HTX fee deduction works

This is the discount most people should use, and the mechanics trip people up:

- **Spot: 25% off your tier's rate.** At Prime 0 that's 0.20% → 0.15% on both maker and taker. The official fee table confirms there's no cap on the deduction amount at any tier.
- **Futures: 5% off.** USDT-M Taker goes from 0.06% to 0.057%.
- **You pay the fee in HTX or TRX.** The system converts the fee at the current market price and deducts the equivalent amount, so you need a balance of whichever token you choose. You can pick only one of the two; they don't stack.
- **To enable it:** log in on web or app → "Personal Center" → "My Fee Rate" → choose your deduction method.
- The old HT token discount was discontinued on 2024-01-22 and replaced by HTX (the HTX DAO governance token). TRX was added as an option on 2024-03-08.

A separate option, point cards, can reduce spot fees too, but they only work with a Classic account. If you're on a Unified account, the HTX deduction is the one that applies to you.

## Futures fees are charged on position value, not your margin

This is where futures traders most often miscalculate. The formula is: fee = number of contracts × contract face value × average fill price × fee rate. That's your **position value**, so leverage multiplies the fee along with the position.

A worked example with HTX's own numbers: 1,000 USDT of margin at 10× leverage gives a 10,000 USDT position. Open and close as Taker at unchanged price and you pay 6 USDT each way, 12 USDT total, which is **1.2% of your margin** for one round trip. The same round trip with maker orders both ways costs 4 USDT, and with the HTX deduction on, Taker both ways is 11.4 USDT. On futures the Taker rate is 3× the Maker rate, so patient limit orders pay for themselves here, unlike on spot.

Funding fees are separate. They settle entirely between longs and shorts; HTX takes no cut. Most USDT-M contracts settle every 8 hours (273 of 380 live contracts at the last check), though 94 settle every 4 hours and 13 every hour, so check your contract's spec. Funding isn't a trading fee and earns no rebate.

## The costs the fee page doesn't headline

- **Deposits are free** in normal cases; you pay the on-chain network fee as sender.
- **Withdrawals are fixed per network**, checked November 2026: USDT costs 0.01 USDT on BEP20, 0.3 on ERC20, Solana and TON, and **1.2 USDT on TRC20** (this recently rose from 0.5, so don't assume old numbers). BTC is 0.00005 BTC, ETH 0.0005 ETH. If you move funds between exchanges often, BEP20 has been the cheapest USDT route. Fees change, so confirm on the withdrawal page before sending.
- **Convert (coin-to-coin swap)** charges no fee but embeds the cost in the quote. Compare it against the spot price before confirming.
- **P2P purchases are 0% fee** on HTX's side, with prices set by advertisers. Card purchases carry issuer, network and acquirer fees plus HTX's spread, and are the most expensive on-ramp.
- HTX has periodically run **zero-fee promotions on selected stablecoin pairs** (USDC/USDT, TUSD/USDT, USDD/USDT, DAI/USDT, BTC/USDD among them). The documented extension ran through mid-2025 with no confirmed renewal since, so check the fee shown on the trading page. Note that zero-fee volume doesn't count toward Prime tiers and earns no rebate.

## How HTX's fees compare

At entry level, HTX's 0.2% spot rate is on the high side: third-party fee trackers put mainstream exchanges like Binance, OKX and Bybit around 0.1% spot Taker, and MEXC lists 0% maker on its major spot pairs. HTX's spot taker rate only reaches that 0.05% MEXC-tier territory at Prime 7. On futures, though, HTX's entry 0.02% / 0.06% is right in line with the big exchanges (Bybit is 0.02% / 0.055%), and coin-margined takers pay slightly less at 0.05%. DefiLlama's measured cost-to-trade figure for HTX is about $7.03 per $10,000 traded, ranking it mid-pack among major centralized exchanges.

The practical read: HTX is a solid second exchange for futures and altcoin trading, and its spot fees are manageable once the deduction and Prime 1 are active. If you're picking a single primary exchange purely on spot fees, the entry rate is the weakest part of HTX's schedule.

## FAQ

**Is HTX the same as Huobi?**
Yes. Founded in 2013 as Huobi, acquired by Tron founder Justin Sun in 2022, rebranded to HTX in September 2023. Same exchange, same fee schedule; the old API hosts still serve the order books.

**Do limit orders save money on HTX spot?**
Not at Prime 0, where maker and taker are both 0.2%. The two rates only split at Prime 1. On futures it's a different story: taker pays three times the maker rate.

**Can I use the referral rebate and Prime discounts together?**
Yes, up to Prime 8 for invited accounts. Rebates are calculated on net fees actually paid, excluding trades covered by vouchers or trial funds and zero-fee trades. If you pay fees in HTX, the rebate settles in HTX; pay in TRX and it settles in TRX.

**How do I check my current tier?**
"Personal Center" → "My Fee Rate" on web or app. The trading page and your trade details also show the exact rate charged on each order.

**Can everyone trade futures on HTX?**
No. HTX's user agreement bars derivatives trading in several jurisdictions, including Taiwan, Israel and New Zealand. Spot services remain available there.

## Who should pay which rate

- **Occasional spot buyer:** turn on the HTX deduction and, if you're comfortable holding some HTX anyway, let the 1.5× counting carry you into Prime 1. Effective taker: 0.1275%.
- **Futures trader:** entry rates are already competitive; use maker orders where possible since taker costs 3× maker, and factor funding into holding costs.
- **High-volume trader:** the ladder down to Prime 5 (0.06% / 0.09% spot) is reachable at 12M USDT of 30-day volume, and remember the Prime 8 ceiling if you signed up via referral.

Before your first trade, two 30-second checks: the fee preview on the order screen (promotions can override the table) and the withdrawal fee for the network you plan to use. Then 👉 [open your HTX account with the referral code](https://www.htx.com/invite/en-us/1f?invite_code=m96vd223) so the fee rebate is running before you place anything.
