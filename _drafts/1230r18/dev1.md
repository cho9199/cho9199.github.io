# round(base x 1.5^lv): the 12-slot price formula behind 168 upgrades in a one-throw flight app

Another teardown of **종이비행기 날리기 (Paper Plane Flight)** — a free Android app released **only in Korea** (Google Play, package `com.cho.skywing`). You set an angle and a gauge, throw a paper plane once, and spend the coins on a workbench (작업대) with **14 tabs of 12 upgrades**. Earlier posts covered the speed cap, the rebirth formula and the late-tab pricing; this one is about the shop's own price formula.

All numbers come from the app's web bundle 1.0. The bundle stores the whole shop as one newline-separated string with 168 rows, each row `tab|name|statKey|perLevel|maxLevel|base|growth`, and computes the next price with one line:

```js
price = Math.round(item.base * Math.pow(item.gr, level));
```

Two details matter more than they look: **the growth rate is a function of the slot inside the tab**, and the price is always computed **from `base`**, never from the previously rounded price.

## The growth rate is the slot number, not the item

For every one of the 168 items, `gr` equals `1.50 + 0.02 * (i % 12)` — I checked all 168 rows and measured 0 mismatches. In other words, all 14 tabs repeat the same 12-slot ladder: slot 1 grows at 1.50, slot 2 at 1.52, ... slot 12 at 1.72. What differs between items is the base price and the max level.

Here is the Throw (던지기) tab, slots 1-12:

| Slot | Growth (gr) | Example item (Throw tab) | Base | Max lv | Total to max |
|---:|---:|---|---:|---:|---:|
| 1 | 1.50 | 힘찬 팔 | 20 | 6 | 416 |
| 2 | 1.52 | 황금 구간 | 52 | 8 | 2,750 |
| 3 | 1.54 | 높은 창문 | 135 | 10 | 18,506 |
| 4 | 1.56 | 도움닫기 | 352 | 6 | 8,431 |
| 5 | 1.58 | 침착한 손 | 914 | 8 | 59,628 |
| 6 | 1.60 | 옥상 개조 | 2,376 | 10 | 431,446 |
| 7 | 1.62 | 근력 훈련 | 6,178 | 6 | 170,149 |
| 8 | 1.64 | 정밀 조준 | 16,064 | 8 | 1,288,383 |
| 9 | 1.66 | 발판 설치 | 41,765 | 10 | 9,990,965 |
| 10 | 1.68 | 전망대 | 108,590 | 6 | 3,430,657 |
| 11 | 1.70 | 투석기 | 282,334 | 8 | 27,732,287 |
| 12 | 1.72 | 대포 팔 | 734,069 | 10 | 230,021,355 |


## Price = round(base x gr^lv), not compounding

The bundle keeps `lv` as the number of levels already bought and shows `Math.round(base * Math.pow(gr, lv))` on the button. If you instead take the previous price and multiply it by `gr`, you drift by one coin on some levels. The first item of the shop, 힘찬 팔 (base 20, gr 1.5, 6 levels):

| lv | round(20 x 1.5^lv) | compounding round(prev x 1.5) | Actual price |
|---:|---:|---:|---:|
| 0 | 20 | 20 | 20 |
| 1 | 30 | 30 | 30 |
| 2 | 45 | 45 | 45 |
| 3 | 68 | 68 | 68 |
| 4 | 101 | 102 | 101 |
| 5 | 152 | 153 | 152 |


At lv 4 the formula gives `20 * 1.5^4 = 101.25 → 101`, while compounding the rounded 68 gives `68 * 1.5 = 102`. The actual button shows **101**. That is a good fingerprint for "computed from base every time" rather than "multiply the last price".

## Max levels come in 6 / 8 / 10, with two exceptions

| Max level | Items | Example |
|---:|---:|---|
| 2 | 3 | 두번째 바람, 탄성 종이, 수호 방울 |
| 3 | 6 | 날갯짓 연습, 긴 날갯짓, 은빛 깃털 |
| 6 | 53 | 힘찬 팔, 도움닫기, 근력 훈련 |
| 8 | 53 | 황금 구간, 침착한 손, 정밀 조준 |
| 10 | 53 | 높은 창문, 옥상 개조, 발판 설치 |


Most items top out at 6, 8 or 10 levels (53 items each). The exceptions are deliberate: the three "bounce" items in the Safety tab (두번째 바람, 탄성 종이, 수호 방울) have only 2 levels (they add +1 bounce each, capped at 6 total), and the six "flap count" items have 3 levels each (+1 flap, so 3 + 18 → capped at 20 in flight).

Taking every item in the shop to max costs **1,743,072,281,062 coins** in total. The single most expensive step is the 10th level of the last Myth tab item, 종이비행기 신 (3,670,344,487 base x 1.72^9 → 483,573,896,952 coins for that one click).

## The 12th slot eats 84% of the total

Because growth compounds inside each item, the 1.72 slot is much steeper than 1.50. Over 9 levels the factor ratio is `1.72^9 / 1.5^9 ≈ 3.42x`. Summing the "total to max" of every item by slot:

| Slot | gr | Items (all 14 tabs) | Total coins to max every item in this slot | Share of all 168 |
|---:|---:|---:|---:|---:|
| 1 | 1.50 | 14 | 2,652,291 | 0.0% |
| 2 | 1.52 | 14 | 17,551,288 | 0.0% |
| 3 | 1.54 | 14 | 118,260,964 | 0.0% |
| 4 | 1.56 | 14 | 53,728,485 | 0.0% |
| 5 | 1.58 | 14 | 380,461,751 | 0.0% |
| 6 | 1.60 | 14 | 2,754,566,308 | 0.2% |
| 7 | 1.62 | 14 | 1,085,830,913 | 0.1% |
| 8 | 1.64 | 14 | 8,221,406,743 | 0.5% |
| 9 | 1.66 | 14 | 63,751,152,038 | 3.7% |
| 10 | 1.68 | 14 | 21,900,473,785 | 1.3% |
| 11 | 1.70 | 14 | 176,957,645,947 | 10.2% |
| 12 | 1.72 | 14 | 1,467,828,550,549 | 84.2% |


Slot 12 (1.72) accounts for **84.2%** of all coins needed to max the shop, and slots 9, 11 and 12 together for 95.8%. The first eight slots — the ones a new player sees first — add up to well under 1% of the total. That is also why the early shop feels cheap: the first item of every tab sits in slot 1 or 2 (base 20-100 coins, gr 1.50-1.52), while the late items are in slots 10-12.

## Using the formula

- Next price for any item: `Math.round(base * Math.pow(1.5 + 0.02 * slot, level))`.
- Two items in different tabs but at the same slot share the same growth rate; compare them by base price.
- Do not estimate with "current price x growth" — it is off by a coin now and then (and the code does not do it that way).
- At max level the button changes to "최대" and stops showing a price.

The app is free, has no sign-up or login, and stores progress on the device under the localStorage key `skywing_v2` (uninstalling removes the save). It is distributed on the Korean Google Play store only: [종이비행기 날리기 (Paper Plane Flight)](https://play.google.com/store/apps/details?id=com.cho.skywing). Numbers were read from bundle 1.0 and may change in updates.
