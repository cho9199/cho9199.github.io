# One line of JavaScript decides your next star: floor(sqrt(d/1000)×3) in a Korean one-throw flight app

Paper Plane Flight (종이비행기 날리기, package `com.cho.skywing`) is a free, Korean-language Android app released on Google Play in South Korea only — a single-country release. You throw a paper plane once, watch it glide across a pixel sunset, spend the coins in a 14-tab workshop, and when you feel like it you "rebirth" (환생) to earn stars.

I unpacked the Capacitor web bundle shipped inside version 1.0 (`skywing_android_1.0.js`, about 900 KB) and read the rebirth code directly. This is the whole of it:

```js
const stars = Math.floor(Math.sqrt(c.best / 1e3) * 3);
t("pre").disabled = stars < 1;
t("pre").textContent = stars < 1
  ? "환생 (먼저 멀리 날아보세요)"
  : "환생: 별 +" + stars + " (현재 " + c.stars + ")";
```

And the click handler (two presses — the first one only arms the button):

```js
t("pre").onclick = () => {
  if (!Hr) { Hr = true; t("pre").textContent = "한 번 더 누르면 초기화됩니다"; return; }
  c.stars += Math.floor(Math.sqrt(c.best / 1e3) * 3);
  c.coins = 0; c.lv = s.map(() => 0); c.best = 0;
  d(); An();
};
```

One detail matters before doing any math: `c.best` is not the raw flight distance. The result screen stores the distance floored to 0.1 m (`Math.floor(A * 10) / 10`), so the formula is evaluated on that floored value.

Short version:

- **Stars = `floor(sqrt(best / 1000) * 3)`**, where `best` is in metres, floored to 0.1 m. The rebirth button unlocks when stars ≥ 1, which happens at a stored record of **111.2 m** (111.1 m gives `floor(0.99996) = 0`; 111.2 m gives `floor(1.0004) = 1`).
- The k-th star needs **1000 · k² / 9 metres**. Stars double only when distance quadruples.
- Each star is **+25% coins** (multiplied into the result total) and **+3% launch speed** (multiplied into the throw velocity).
- Rebirth resets coins, all **168 upgrade levels** and the record to 0; it keeps stars, the throw counter and today's missions.
- The ceiling is **60 stars at 400,000 m** → coins ×16.00, launch speed ×2.80.

## 1. The threshold ladder

For a star count of `k`, the minimum record is `1000 * k^2 / 9`, so the first star appears at `1000/9 = 111.111… m`. Because `best` is floored to 0.1 m, 111.1 m still gives 0 stars and 111.2 m gives 1. Here is the ladder in the app's stored 0.1 m step:

| Stars | Minimum record | More than the previous star |
|---:|---:|---:|
| 1 | 111.2 m | — |
| 2 | 444.5 m | +333.3 m |
| 3 | 1,000.0 m | +555.5 m |
| 4 | 1,777.8 m | +777.8 m |
| 5 | 2,777.8 m | +1,000.0 m |
| 6 | 4,000.0 m | +1,222.2 m |
| 7 | 5,444.5 m | +1,444.5 m |
| 8 | 7,111.2 m | +1,666.7 m |
| 9 | 9,000.0 m | +1,888.8 m |
| 10 | 11,111.2 m | +2,111.2 m |
| 11 | 13,444.5 m | +2,333.3 m |
| 12 | 16,000.0 m | +2,555.5 m |
| 13 | 18,777.8 m | +2,777.8 m |
| 14 | 21,777.8 m | +3,000.0 m |
| 15 | 25,000.0 m | +3,222.2 m |
| 20 | 44,444.5 m | — |
| 30 | 100,000.0 m | — |
| 60 | 400,000.0 m | — |

The gap between star `k` and star `k+1` is linear in `k`:

```
d(k)   = 1000 * k^2 / 9
Δ(k)   = d(k+1) - d(k) = 1000 * (2k + 1) / 9
```

Meanwhile the star yield per metre — the derivative of `3 * sqrt(d / 1000)` — is `1.5 / sqrt(1000 * d)`. At a 1,000 m record that is 0.0015 stars per metre (one star per ~667 m); at 25,000 m it is 0.0003 stars per metre (one star per ~3.3 km). Every doubling of the star count costs four times the distance.

## 2. What a star actually buys

`c.stars` enters two multipliers:

- **Coin total:** `(1 + 0.25 * stars)` applied to the sum of distance coins, perfect-gust coins, sky coins, flat coins and king coins.
- **Launch speed:** `(1 + 0.03 * stars)` multiplied into the initial throw velocity `64 * (1 + throwPower) * (1 + 0.03 * stars) * (0.6 + 0.4 * gauge) * (1.25 if perfect)`.

| Stars | Coins | Launch speed |
|---:|---:|---:|
| 1 | ×1.25 | ×1.03 |
| 3 | ×1.75 | ×1.09 |
| 6 | ×2.50 | ×1.18 |
| 10 | ×3.50 | ×1.30 |
| 20 | ×6.00 | ×1.60 |
| 30 | ×8.50 | ×1.90 |
| 60 | ×16.00 | ×2.80 |

At the last region (은하 끝, 400,000 m) the formula tops out at 60 stars. The region distance scale also multiplies coin values by `1.9^region` (region index 0 through 11), so the last region is worth 1,164.90× the first. That 60-star ceiling is the only hard cap on income growth from stars.

## 3. The reset clause, and the "rebirth now vs push" comparison

Rebirth sets coins to 0, all 168 upgrade levels to 0 and the record to 0. It keeps stars, the throw counter (`runs`) and today's missions (`dm`). So a rebirth is a deposit: `stars += floor(3 * sqrt(best / 1000))`.

That gives a clean way to compare "rebirth now" with "push for one more star". Take a 1,000 m record, which is 3 stars:

- **Two rebirth cycles** that each reach 1,000 m use 2,000 m of flying in total and yield 6 stars.
- **One long push** from 1,000 m to 4,000 m — the 6-star threshold — uses 3,000 m more in a single flight.

By distance alone, two shorter cycles beat one long hold. The catch is that after a rebirth the 168 upgrades are gone, so the second climb takes longer per metre; what softens that is the star bonus itself — ×1.75 coins and ×1.09 launch speed at 3 stars.

The zone where pushing makes sense is narrow: from 1,000 m the 4th star is +777.8 m (1,777.8 m), the 5th is +1,000 m (2,777.8 m), the 6th is +1,222.2 m (4,000 m). Past that the next-star gaps keep growing — at 9,000 m the 10th star is +2,111.2 m away, at 21,777.8 m the 15th is +3,222.2 m away. And because the formula is a square root, there are stretches where +1,000 m buys no star at all: from 10,000 m (9 stars) to 11,000 m (still 9 stars), the 10th-star boundary sits at 11,111.2 m.

## 4. Star thresholds at the region boundaries

The app's 12 regions unlock at fixed distances (0, 300, 800, 1,500, 3,000, 6,000, 12,000, 24,000, 50,000, 100,000, 200,000, 400,000 m). Feeding those into the star formula gives the natural checkpoints:

| Region unlock | Stars at that record |
|---|---:|
| 300 m | 1 |
| 800 m | 2 |
| 1,500 m | 3 |
| 3,000 m | 5 |
| 6,000 m | 7 |
| 12,000 m | 10 |
| 24,000 m | 14 |
| 50,000 m | 21 |
| 100,000 m | 30 |
| 200,000 m | 42 |
| 400,000 m | 60 |

## 5. Why the formula is shaped this way

A square-root reward has two properties that fit a short-session flight loop:

1. **The first star is cheap.** 111.2 m is below the first region unlock (300 m) and below even a no-upgrade perfect throw. In the bundle's own physics, with zero upgrades and a gauge-perfect throw at 21°–25°, the plane carries about 840–846 m in roughly 16 s (a small Python re-implementation of the bundle's lift/drag loop, with wind rings and birds excluded). So the first rebirth is always one throw away, and the button that says "rebirth (fly farther first)" flips to "rebirth: star +1" after the very first good throw.
2. **The ceiling is visible.** 60 stars at 400,000 m is a finite target, and the linear star bonus caps at ×16 coins and ×2.80 speed. Combined with the price curve of the late tabs (a separate post), the numbers stay inside 64-bit integer range — the single most expensive upgrade, 종이비행기 신, costs 1,150,106,608,709 coins over 10 levels, and the `1.9^11` coin scaling is what makes that reachable rather than absurd.

## Caveats

The app is free with optional rewarded ads (boost ×1.3, king-coin ×2/×3, +50% coins), has no sign-in, and saves to `skywing_v2` on the device. It is listed on Google Play in South Korea only. Every number above comes from reading the release bundle's JavaScript and re-implementing its formulas in a local script; nothing here is a measured play session, and a later version may change the numbers.
