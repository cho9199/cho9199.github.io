# The speed cap hidden in one line of JavaScript: 300 x (1 + pow) x (1 + 2 x dive)

This is the third teardown of **종이비행기 날리기 (Paper Plane Flight)**, a free one-throw flight app for Android that is released **only in Korea** (Google Play, package `com.cho.skywing`). Earlier posts looked at the rebirth formula and the upgrade pacing. This one is about a line in the flight loop that quietly decides how fast the paper plane can ever go:

```js
const J = 300 * (1 + f.pow) * (1 + f.dive * 2);
B -= Math.max(0, B - J) * 0.8 * dt;
```

`B` is the forward speed. `f.pow` is the sum of every "throw speed" upgrade, `f.dive` the sum of every "dive acceleration" upgrade. Everything below is read straight from the app's bundle 1.0 and computed with the same formulas; the numbers are reproducible from the snippets in this post.

## The whole flight loop in five lines

For context, here is the core of the per-frame update (with numbers from bundle 1.0):

```js
const F  = 0.14 * (1 + f.glide);
const pe = Math.max(0.15, 1 - O / (500 * (1 + f.alt)));
let Q = -9.8 + Math.min(F * Math.min(B, 70) * pe, 14);
if (holding && holdTime > 0.18) Q -= 24;        // dive: extra downward acceleration
M += Q * dt; M -= M * 0.6 * dt;
if (M < 0) B += -M * (0.15 + f.dive) * dt;      // descending speed turns into forward speed
B -= B * 0.04 * (1 - f.drag) * (1 - f.dur) * dt;
B -= Math.max(0, B - J) * 0.8 * dt;             // the speed cap
```

So there are three forces competing on forward speed: the lift-to-speed conversion when diving, drag (0.04/s base, reduced by two stats capped at 90%), and the cap `J`.

## The gap to the cap closes exponentially

The cap does not clip speed hard. It removes 80% of the excess per second, so the gap `B - J` decays like `e^(-0.8 t)`:

| Remaining gap | Time to close |
|---|---:|
| 50% | 0.87 s |
| 75% | 1.73 s |
| 90% | 2.88 s |
| 99% | 5.76 s |

A gust or a dive can push `B` above `J` for a moment, but within a few seconds the extra speed is absorbed back to the ceiling. In that sense the cap is the backstop that keeps the whole speed system finite.

## Launch speed never reaches the cap by itself

Launch speed is:

```
N = 64 * (1 + pow) * (1 + 0.03 * stars) * (0.6 + 0.4 * gauge) * perfect(1.25) * boost(1.3)
B = N * cos(angle),  M = N * sin(angle)
```

At maximum gauge (0.90), perfect throw and the ad boost, that is `99.84 * (1 + pow)` m/s, and at a 21 degree angle about `93.2 * (1 + pow)`. The cap at dive 0 is `300 * (1 + pow)` — more than three times larger. Even with throw speed maxed at +1,785%, a simulation gives a peak of 1,306.5 m/s against a cap of 5,655 m/s (21 degrees, perfect throw, no gust rings, no birds, no coins). Diving continuously from 0.2 s with dive maxed (+908%) peaks at 361.0 m/s against a cap of 5,748 m/s. **The cap never binds on launch or on diving alone.**

## Then when does the cap bind?

Gust rings. Each perfect gust adds

```
(22 + 18 * (1 + f.perf)) * (1 + f.gustF) * (1 + B / 600)
```

The `(1 + B / 600)` term makes gust rewards grow with speed. When rings are passed perfectly, speed snowballs: in a simulation that assumes every ring is a perfect pass (a theoretical upper bound — it adds +4 upward speed per ring too), a modest wind-tab build (+105% perfect bonus, +80% gust strength, +60% gust frequency) passes the 300 m/s cap at **2.29 s** and spends **177 of the 180 seconds** capped, peaking at 553.4 m/s over 146 rings.

Raising the cap then directly raises the peak:

- add +100% throw speed (cap 600): peak 1,216.3 m/s
- add +100% dive acceleration (cap 900): peak 1,709.5 m/s

So in practice the design is a loop: gust rings push speed up with a `(1 + B/600)` feedback, and `300 * (1 + pow) * (1 + 2 * dive)` is the valve at the end of it.

## Dive acceleration: two multipliers for the price of one

Dive acceleration does double duty:

1. **Cap**: every +1% of dive adds +2% to the cap (`1 + 2 * dive`).
2. **Conversion**: when descending (`M < 0`), `B += -M * (0.15 + f.dive) * dt`. At dive 0, 15% of the downward speed becomes forward speed each second; at dive max (+908%) it is 923% per second.

It also has a cost: holding the screen for more than 0.18 s adds -24 m/s^2 of downward acceleration, and the dive stat itself has 10 items across speed, altitude and booster tabs:

| Tab | Item | Per level | Max | First level | Total to max | Coins per +1.0 |
|---|---|---:|---:|---:|---:|---:|
| 속도 | 급강하 훈련 | +5% | 8 | 208 | 10,997 | 27,492 |
| 속도 | 음속 돌파 | +9% | 10 | 9,505 | 1,725,968 | 1,917,742 |
| 속도 | 광속 접기 | +13% | 6 | 434,360 | 13,722,629 | 17,593,114 |
| 고도 | 상승 기류 | +6% | 10 | 3,380 | 463,344 | 772,240 |
| 고도 | 성층권 진입 | +9% | 10 | 59,407 | 10,787,437 | 11,986,041 |
| 고도 | 중간권 항법 | +12% | 10 | 1,044,135 | 249,776,491 | 208,147,076 |
| 고도 | 궤도 진입 | +15% | 10 | 18,351,722 | 5,750,532,906 | 3,833,688,604 |
| 부스터 | 태엽 모터 | +7% | 6 | 5,273 | 126,296 | 300,705 |
| 부스터 | 이온 엔진 | +11% | 8 | 240,954 | 19,325,267 | 21,960,531 |
| 부스터 | 특이점 엔진 | +15% | 10 | 11,011,033 | 3,450,319,681 | 2,300,213,121 |


Dive maxes out at +908%: cap multiplier 19.16x (300 -> 5,748 m/s) and conversion factor 9.23x.

## Drag reduction and speed retention both cap at 90%

```
B -= B * 0.04 * (1 - drag) * (1 - dur) * dt
```

Base decay is 4% of speed per second (time constant 25 s). Drag reduction has 10 items summing to +430%, and speed retention has 7 items summing to +292%, but both are clamped at 0.9 in code. With both at 90% the decay is `0.04 * 0.1 * 0.1 = 0.0004` per second (time constant 2,500 s), so buying past 90% on either stat does nothing.

Drag reduction items:

| Item | Per level | Max | First level | Total to max |
|---|---:|---:|---:|---:|
| 매끈한 종이 | +3% | 10 | 203 | 27,828 |
| 가벼운 클립 | +4.5% | 10 | 3,564 | 647,169 |
| 진화 | +6% | 10 | 62,648 | 14,986,566 |
| 용의 날개 | +7.5% | 10 | 1,101,103 | 345,031,873 |
| 매끈한 표면 | +2% | 6 | 80 | 1,663 |
| 공기 칼날 | +4% | 8 | 3,656 | 238,509 |
| 플라즈마 잉크 | +6% | 10 | 167,062 | 39,964,335 |
| 태양풍 | +3% | 10 | 135,200 | 18,533,719 |
| 목성 스윙바이 | +5% | 6 | 6,178,316 | 170,157,702 |
| 블랙홀 슬링샷 | +7% | 8 | 282,334,191 | 27,732,305,923 |


Speed retention items:

| Item | Per level | Max | First level | Total to max |
|---|---:|---:|---:|---:|
| 두꺼운 종이 | +2.5% | 8 | 78 | 4,124 |
| 코팅 종이 | +4% | 8 | 1,371 | 89,442 |
| 탄소 종이 | +5.5% | 8 | 24,095 | 1,932,495 |
| 은빛 날개 | +7% | 8 | 423,501 | 41,598,432 |
| 초음속 접기 | +3.5% | 6 | 1,406 | 33,676 |
| 제트 노즐 | +5.5% | 8 | 64,254 | 5,153,373 |
| 마하 날개 | +7.5% | 10 | 2,936,276 | 920,085,417 |


## The cheapest ladder to a higher cap

Since `cap = 300 * (1 + pow) * (1 + 2 * dive)`, the only ingredients are the 21 throw-speed items (+p) and the 10 dive items (+2p). Sorting every level step by "price / cap increase" while respecting the in-item order (a greedy approximation — each item's next level is only available after its previous one) gives:

| Cap factor | Speed cap (m/s) | Coins spent | Steps | Last step |
|---:|---:|---:|---:|---|
| x1.25 | 375 | 264 | 5 | 힘찬 팔 lv 5 (101 coins) |
| x1.5 | 450 | 940 | 8 | 급강하 훈련 lv 2 (316 coins) |
| x2 | 600 | 3,893 | 14 | 급강하 훈련 lv 4 (730 coins) |
| x3.06 | 917 | 23,143 | 27 | 상승 기류 lv 1 (3,380 coins) |
| x4.12 | 1,238 | 71,521 | 37 | 태엽 모터 lv 2 (8,226 coins) |
| x6.11 | 1,834 | 302,283 | 56 | 가속 페달 lv 1 (24,713 coins) |
| x11.02 | 3,306 | 3,376,731 | 98 | 가속 페달 lv 5 (170,210 coins) |
| x21.1 | 6,331 | 107,387,647 | 160 | 소행성대 lv 2 (3,802,040 coins) |
| x31.05 | 9,314 | 2,281,484,819 | 216 | 태초의 종이 lv 2 (119,992,032 coins) |


The early rungs are cheap: a 2x cap (600 m/s) costs 3,893 coins, a 4x cap (1,238 m/s) costs 71,521 coins. Pushing the cap to 10x costs over 3.3 million coins. Early on the best cap-per-coin items are 급강하 훈련 (Dive Training, 208 coins, +5% dive per level = +10% cap) and 상승 기류 (Rising Current, 3,380 coins, +6% dive = +12% cap).

## Takeaway

- The cap is `300 * (1 + pow) * (1 + 2 * dive)` and excess speed decays at 0.8/s.
- Launch and dive alone never reach it; perfect gust chains do, because each gust pays `(1 + B / 600)`.
- Dive acceleration is twice as efficient as throw speed for raising the cap, and it also turns descending speed into forward speed.
- Drag reduction and speed retention both cap at 90%; past that, extra levels do nothing.

The app is free, has no sign-up or login, and stores progress on the device under the key `skywing_v2` (removing the app removes the save). It is distributed only on the Korean Google Play store: [종이비행기 날리기 (Paper Plane Flight)](https://play.google.com/store/apps/details?id=com.cho.skywing). Numbers are from bundle 1.0 and may change in updates.
