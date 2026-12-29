# Five tabs, 60 upgrades, 99.35% of the cost: how a Korean one-throw flight app paces its late-tab prices

Paper Plane Flight (종이비행기 날리기, `com.cho.skywing`) is a free Korean-language Android app released on Google Play in South Korea only — single country, no sign-in. Version 1.0 ships a Capacitor web bundle whose workshop is entirely data-driven: all **168 upgrades** are a single 168-line string, one line per item, in the form

```
tab|name|key|step|maxLevel|basePrice|growthRate
```

The first line is `던지기|힘찬 팔|pow|0.05|6|20|1.5` and the last is `신화|종이비행기 신|distM|0.3|10|3670344487|1.72`. The whole pricing engine is two lines of JavaScript:

```js
const price = C => Math.round(C.base * Math.pow(C.gr, c.lv[C.i]));
const unlocked = C => C.i % 12 === 0 || c.lv[C.i - 1] > 0;
```

That is: 14 tabs × 12 upgrades; price is `round(base * growth^level)`; within a tab, an item opens only after the previous one has at least one level.

This post is about the last **five** tabs — 부스터 (Booster), 연구소 (Lab), 전설 (Legend), 우주 (Space) and 신화 (Myth) — which hold 60 of the 168 upgrades and **99.3535% of the total cost to max everything** (1,731,803,330,288 of 1,743,072,281,062 coins; the first nine tabs together are only 11,268,950,774).

## The five late tabs

| Tab | Entry price | Top-priced item | Tab total to max | Share of the late 60 | Stats it touches |
|---|---:|---|---:|---:|---|
| 부스터 | 300 | 특이점 엔진 1,450,721,630 | 4,097,326,260 | 0.24% | throw power, gust strength, flap force, dive accel |
| 연구소 | 1,500 | 만물 이론 7,253,608,414 | 20,486,632,442 | 1.18% | coin multiplier, throw power, glide, altitude limit |
| 전설 | 5,000 | 창조주의 접기 24,178,694,801 | 68,288,774,737 | 3.94% | throw power, glide, coin multiplier, perfect bonus, gust radius |
| 우주 | 20,000 | 은하 항로 96,714,779,338 | 273,155,099,300 | 15.77% | altitude limit, throw power, drag reduction, glide |
| 신화 | 100,000 | 종이비행기 신 483,573,896,952 | 1,365,775,497,549 | 78.86% | coin multiplier, distance coins, golden-coin chance, glide, throw power |

Four numbers stand out.

1. **Entry prices step ×5, ×3.33, ×4, ×5** (300 → 1,500 → 5,000 → 20,000 → 100,000). Each tab opens with a "hook" item that is cheap relative to its own tab: 종이 로켓 (+5% throw power for 300, total 6,235 to max), 비행 연구 (+8% coin multiplier for 1,500, total 31,173), 전설의 접기 (+5% throw power for 5,000, total 103,907), 대기권 탈출 (+15% altitude limit for 20,000, total 415,625), 신화의 시작 (+8% coin multiplier for 100,000, total 2,078,125).
2. **Every late tab has the same 84% heavy tail.** In all five tabs, the single most expensive item is ~84% of the tab's total (special: 특이점 엔진 is 3,450,319,681 of 부스터's 4,097,326,260 = 84.2%). The reason is structural: the top item of each tab is its 12th item, and the 12th item of every tab (except the 2-level bounce item in the safety tab) is **10 levels at growth rate 1.72**. The geometric sum `Σ 1.72^0…1.72^9 = 313.4` makes a maxed item cost ~313× its first price, and its last single level is 1.72^9 = 138.5× base, i.e. **42% of the item's total**. (The 20 ten-level items in the late tabs are split evenly: 5 each at 1.54, 1.60, 1.66 and 1.72.)
3. **The growth rates are a flat, repeating palette.** Across all 168 definitions, the twelve rates 1.50, 1.52, … 1.72 (step 0.02) each appear exactly **14 times** — once per tab. In the late 60, each rate appears exactly 5 times. Max levels are equally regular: the late tabs hold 20 items at 6 levels, 20 at 8, and 20 at 10 (globally 53/53/53, plus the six 3-level flap items and three 2-level bounce items).
4. **The last item is gated behind a full pass of the tab.** Because item `i` needs `lv[i-1] > 0`, buying level 1 of the 12th item in 신화 (종이비행기 신) first requires level 1 of all 11 earlier 신화 items — 5,964,247,293 coins in level-1 purchases (and 3,670,344,487 for the item itself). The same cumulative gate is 1,192,849,458 in 우주, 298,212,364 in 전설, 89,463,710 in 연구소 and 17,892,741 in 부스터.

## The same stats, re-sold at a multiplier

The late tabs re-sell stats from the first nine. Throw power (`pow`) is the clearest case — it appears in 7 of the 14 tabs (early: 던지기, 속도; late: all five). Normalising each upgrade to "coins per +100% stat" (maxed total ÷ max gain), the unit price never stays flat:

| Where | Item | Coins per +100% throw power |
|---|---|---:|
| 던지기 | 힘찬 팔 | 1,387 |
| 던지기 | 도움닫기 | 16,059 |
| 부스터 | 종이 로켓 | 20,783 |
| 속도 | 로켓 잉크 | 98,881 |
| 던지기 | 근력 훈련 | 226,865 |
| 전설 | 전설의 접기 | 346,357 |
| 연구소 | 바람 터널 | 412,406 |
| 부스터 | 고무줄 발사 | 1,117,934 |
| 우주 | 궤도 투척 | 5,498,736 |
| 연구소 | 양자 접기 | 28,766,498 |
| 속도 | 충격파 타기 | 79,235,177 |
| 전설 | 고대 설계도 | 95,888,161 |
| 부스터 | 핵융합 잉크 | 99,910,596 |
| 연구소 | 시공간 연구 | 263,896,915 |
| 신화 | 은하수 길 | 372,651,969 |
| 우주 | 소행성대 | 383,552,480 |
| 우주 | 중성자별 | 3,518,625,336 |
| 전설 | 태초의 종이 | 4,952,197,504 |
| 신화 | 초신성 | 17,593,126,616 |

Two things in that table are worth a second look:

- **The tabs are not a strict ladder by unit price.** 전설의 접기 (346,357 per +100%) is *cheaper per unit* than 연구소's second throw-power item 바람 터널 (412,406), even though 전설 opens at 5,000 coins and 연구소 at 1,500. The ordering comes from `step` (0.05 vs 0.0625) and `max` (6 vs 8), not from the tab order.
- **The top of each tab is where the multiplier explodes.** From the cheapest throw-power item (1,387) to the priciest (초신성, 17.6 billion) is a factor of ~12.7 million. That is the pace: cheap first steps in the early tabs, then a 15× bump at the 부스터 entry, ~20× more going up one tier, and 60–70× between the last two tabs.

## Three caps that make some late-tab coins overflow

The bundle clamps five stats after summing: drag reduction, speed retention and collision damage at 90%, bird evasion at 95%, golden zone at +0.30, golden-coin chance at 60%, gust radius at +250%. Three of those capped stats are sold again in the late tabs:

| Late items | Stat (cap) | Coins to max them | Cheaper way to already be at the cap |
|---|---|---:|---|
| 태양풍, 목성 스윙바이, 블랙홀 슬링샷 (우주) | drag reduction (90%) | 27,920,997,344 | 680,316 coins (매끈한 종이 10, 가벼운 클립 10, 매끈한 표면 1, 공기 칼날 1 → 91% → clamped 90%) |
| 비전서, 용의 숨결 (전설) | gust radius (+250%) | 872,570,986 | 6,308,048 coins (넓은 바람 10, 회오리 6, 바람 지배자 4 → +264% → clamped 250%) |
| 노을 계약, 성운 속으로 (신화) | golden-coin chance (60%) | 6,534,432,117 | 359,689 coins (행운의 클로버 6 = 18%, 대박 7단계 = +47.25% → clamped 60%) |

Those seven items total 35,328,000,447 coins — 2.04% of the late-tab cost — and their effect is already capped before they are bought, unless the player skipped the cheap early items. From a pacing point of view this reads as a deliberate "trap" (or simply a stat list generated without checking the caps); either way, a completionist chasing 100% of the workshop pays for it.

## How the curve reads as pacing design

Put together, the late-tab stretch is four layers of the same trick:

1. **A cheap hook per tab** (300 → 100,000) that converts a player from "I finished the early tabs" to "I own something in the new tab" at a price they can reach in one or two good flights.
2. **A geometric per-item curve** (`round(base * gr^lv)`, `gr` from 1.5 to 1.72, 6/8/10 levels) that turns every upgrade into a smooth 100×–300× spend staircase from its first level to its last.
3. **A chain gate inside each tab** (`lv[i-1] > 0`) that forces level 1 of every predecessor, so a tab cannot be skipped straight to its best item — opening the 12th item of 신화 means 5.96 billion coins of level-1 purchases.
4. **A 1.9× coin scale per region** (0 through 11; 1,164.90× at the last region) plus the rebirth star bonus (up to ×16 coins at 60 stars) that is sized to match the 100×–10^11 spend staircase.

The bundle has no server, no analytics hook in the workshop code, and no account; the whole economy — 168 rows of `tab|name|key|step|max|base|gr` and two lines of arithmetic — travels inside the app. It is a compact example of tuning an idle-style progression with nothing but a data table: twelve growth rates repeated once per tab, three max-level sizes, one 84% heavy tail per tab, and a handful of caps that quietly make the last few billion coins optional.

Source: the version 1.0 Capacitor bundle `skywing_android_1.0.js` of the Korean-only Android release (package `com.cho.skywing`). All totals were computed locally from the 168 definitions with a Python script (`round(base * gr**lv)` summed per item, per tab, and overall); no play session was recorded, and a later version may change the numbers.
