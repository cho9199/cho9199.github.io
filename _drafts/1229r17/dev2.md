# A 22-metre hitbox and 1.9x per region: king-coin hunting math in a Korean one-throw flight app

Another teardown of **종이비행기 날리기 (Paper Plane Flight)** — a free Android app, released **only in Korea** (package `com.cho.skywing`), where you fold a paper plane, pick an angle and a gauge value, throw it once, and spend the coins on a 14-tab workbench. This post digs into the "king coin": where it spawns, how big the pickup box is, how its value scales, and when the king-coin ad buttons beat the generic +50% coin ad.

## Spawning: 250-400 m first, then (350-600 + 8 x speed) m

The first king coin is placed between **250 and 400 m** into the flight (`z(250, 400)`). After that the spawner advances its marker by

```
z(350, 600) + B * 8   metres
```

where `B` is the current forward speed and `z(a, b)` a uniform random number. Because the gap includes `8 * speed`, faster flights see fewer king coins:

| Speed (m/s) | Min gap (m) | Max gap (m) | Average (m) |
|---:|---:|---:|---:|
| 30 | 590 | 840 | 715 |
| 60 | 830 | 1,080 | 955 |
| 100 | 1,150 | 1,400 | 1,275 |
| 200 | 1,950 | 2,200 | 2,075 |
| 400 | 3,550 | 3,800 | 3,675 |
| 800 | 6,750 | 7,000 | 6,875 |


Altitude is `clamp(O + z(0, 25), 12, 260)` — always **at or above** the plane's current altitude `O`, and clamped to 12-260 m. On screen it is drawn as a 20x20 px gold square marked "G".

## The pickup box is a 22 m square

```js
const dx = coin.x - A, dy = coin.y - O;
if (dx <= 11 && dx >= -step - 11 && Math.abs(dy) < 11) { /* collected */ }
```

Vertically it is `|dy| < 11 m` — a **22-metre-tall window** centered on the coin. Horizontally the check also covers the distance moved in the current frame (`-step`), so fast planes cannot skip past a coin between frames. Since coins spawn 0-25 m above the plane, the vertical check is the one that matters: a single flap (short tap, `M = max(M, 0) + 8*(1 + flapF)`, plus forward speed +5) is roughly enough to gain 11 m.

## Value: round((40 + 3 x sqrt(distance)) x 1.9 ^ region)

```js
q += Math.round((40 + Math.sqrt(Math.max(A, 0)) * 3) * Math.pow(1.9, region));
```

- `A` is the distance at the **moment of pickup**.
- `region` is the 0-based index of the region that `A` falls in: 옥상 골목 0, 동네 지붕 300, 논밭 800, 강변 1,500, 숲 3,000, 산자락 6,000, 구름바다 12,000, 별빛 하늘 24,000, 달빛 바다 50,000, 오로라 100,000, 성운 200,000, 은하 끝 400,000 m.

The distance term grows slowly (square root), but the region multiplier `1.9^region` is brutal: crossing one region boundary makes a king coin worth 1.9x. The result row "왕코인" is this raw value multiplied by the run's coin multiplier `(1 + coinM) * (1 + 0.25 * stars)`.

| Eaten at | Region | King coin value (before multipliers) |
|---:|---|---:|
| 100 m | 옥상 골목 | 70 |
| 300 m | 동네 지붕 | 175 |
| 800 m | 논밭 | 451 |
| 1,000 m | 논밭 | 487 |
| 1,500 m | 강변 | 1,071 |
| 3,000 m | 숲 | 2,663 |
| 6,000 m | 산자락 | 6,744 |
| 12,000 m | 구름바다 | 17,343 |
| 24,000 m | 별빛 하늘 | 45,119 |
| 50,000 m | 달빛 바다 | 120,723 |
| 100,000 m | 오로라 | 319,036 |
| 200,000 m | 성운 | 847,093 |
| 400,000 m | 은하 끝 | 2,256,843 |


## King-coin ads vs the +50% ad

At the result screen there are three optional reward ads:

- **King coin x2** — 1 ad, adds `J = round(kingCoinValue * multiplier)`
- **King coin x3** — 2 ads, adds `2J`
- **Watch ad for +50% coins** — 1 ad, adds `round(total * (0.5 + adBonus))` where `total` is the whole run's payout

Both king-coin buttons are hidden when `J == 0` (no king coin collected in that run). Comparing per ad:

- x2 (1 ad) gives `J`; +50% (1 ad) gives `0.5 * total`.
- **x2 beats +50% when `kingCoin > distance + perfectGust + skyCoin + flatCoin`** (the king coin is more than half of the pre-multiplier total).
- **x3 (2 ads) beats +50% when `3 * kingCoin > distance + perfectGust + skyCoin + flatCoin`** (the king coin is more than a quarter of the pre-multiplier total).

| Pre-multiplier total | King coin | Multiplier | Result total | J (king coin x mult) | +50% (1 ad) | x3 bonus (2 ads) | Better |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1,603 | 487 | x1.89 | 3,030 | 920 | 1,515 | 1,840 | x3 |
| 1,900 | 200 | x1.89 | 3,591 | 378 | 1,796 | 756 | +50% |
| 990 | 900 | x1 | 990 | 900 | 495 | 1,800 | x3 |
| 850 | 100 | x1 | 850 | 100 | 425 | 200 | +50% |


One more detail from the code: the +50% button computes `round(R.tot * (0.5 + adB))` on the **current** total, and x3 adds 2J to that total before you press it. So if you are going to watch both, **watch x3 first**: in the example with total 3,591 and J 378, x3 raises the total to 4,347, and the +50% ad then pays 2,174 instead of 1,796 — a 378-coin difference. In the second example (total 18,850, J 4,875 with +30% coin multiplier and 6 stars) the gap is 14,300 vs 9,425.

## A short hunting route

1. First king coin at 250-400 m: the gold "G" square appears about 0-25 m above you — nudge up early.
2. The vertical window is ±11 m; a short tap (flap) adds +8 m/s upward speed. Tap once when the coin reaches the middle of the screen.
3. Prefer coins right after a region boundary: the same distance pays 1.9x more in the next region.
4. On the result screen, compare the numbers written on the buttons (`+J` vs the +50% amount) and press the larger one; watching x3 first enlarges the +50% payout.
5. If you collected no king coin at all, the x2/x3 buttons simply do not appear.

## Takeaway

- Spawn: 250-400 m first, then `z(350,600) + 8 * speed` metres; altitude `clamp(O + z(0,25), 12, 260)`.
- Pickup: `|dy| < 11 m` and the frame-spanning horizontal check (22 m square window).
- Value: `round((40 + 3*sqrt(A)) * 1.9^region)` with `A` at pickup time; then multiplied by `(1 + coinM) * (1 + 0.25 * stars)`.
- x2 is worth it when the king coin exceeds the other four lines combined; x3 when 3x the king coin does; watch x3 before +50%.

The app is free, has no login, and keeps progress on the device (`skywing_v2`), so uninstalling deletes the save. It is on the Korean Google Play store only: [종이비행기 날리기 (Paper Plane Flight)](https://play.google.com/store/apps/details?id=com.cho.skywing). Values come from bundle 1.0 and may change with updates.
