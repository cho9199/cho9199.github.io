# Six pure functions in 29 lines: the flight model shared by both builds of a one-throw paper plane app

**종이비행기 날리기 (Paper Plane Flight)** is a free Android app from Korea: you set an angle and a power, throw a paper plane, tap to flap, hold to dive, and see how far it goes. Earlier posts here took apart its price formula, its speed cap, its king-coin hitbox, the star formula and its x1–x8 time scale.

This post looks at the one file all of those numbers come from: `src/game/flight-balance.js`, 29 lines, whose first line is a comment worth quoting — `// Flight tuning is shared by both game builds.` Everything below is read from that file and the call sites around it.

## The constants first

```js
export const REGION_LENGTH_SCALE = 8;

export const speedLimit = s => 105 * (1 + s.pow) * (1 + s.dive * 2);
```

`s` is the stat object: every upgrade in the app adds a flat amount to exactly one key (`pow`, `dive`, `glide`, `alt`, `drag`, `dur`, `distM`, `gustF`, `stars` lives on the profile instead). At zero upgrades the speed cap is **105 m/s**; `pow` multiplies it by `(1 + pow)` and `dive` multiplies it by `(1 + 2 × dive)` — the one stat that appears with a factor of 2.

`REGION_LENGTH_SCALE = 8` is the quiet one: regions are laid out on a base table (0, 300, 800, …) but scaled by 8 before the app uses them, which is how the same 17 area names became the **85 zones** the HUD counts (`지역 NN / 85`). It also appears in `distanceReward` below, so distance is converted back before it is paid.

## launchSpeed: a throw is five multipliers

```js
export function launchSpeed(power, s, stars, gold, boost) {
  return 42 * (1 + s.pow) * (1 + .03 * stars)
           * (.6 + .4 * power) * (gold ? 1.12 : 1) * (boost ? 1.3 : 1);
}
```

- `42` m/s is the ceiling of an unaugmented, perfect throw.
- `(.6 + .4 * power)` maps the gauge position `power` (0–1) onto 60–100 % of that ceiling.
- `gold` is the perfect-release window: `|gv − 0.82| < 0.08 + s.zone` in the flight loop — a silent **+12 %**.
- `boost` is the rewarded-ad start: **+30 %**.
- `stars` is the rebirth count: **+3 % each** (a different rate from the coin bonus, which is +25 % each).

A zero-upgrade gold-zone release (the gauge at 0.82) is `42 × (0.6 + 0.4 × 0.82) × 1.12 = 43.65` m/s before any boost; the same throw released at power 0.6 is `42 × 0.84 = 35.28` m/s, and a release at the very bottom of the gauge is 25.2 m/s.

## advanceFlight: gravity, lift, and three lines that subtract speed

```js
export function advanceFlight(vx, vy, y, dt, s, diving) {
  const altitude = Math.max(.15, 1 - y / (500 * (1 + s.alt)));
  const lift = .12 * (1 + s.glide) * Math.min(vx, 75) * altitude;
  const ay = -9.8 + Math.min(lift, 12 * (1 + s.glide)) - (diving ? 24 : 0);
  vy = (vy + ay * dt) * (1 - .6 * dt);
  if (vy < 0) vx += -vy * (.15 + s.dive) * dt;
  vx -= vx * .055 * (1 - s.drag) * (1 - s.dur) * dt;
  vx -= Math.max(0, vx - speedLimit(s)) * .8 * dt;
  vx = Math.max(0, vx);
  return { vx, vy, y: y + vy * dt };
}
```

Read top to bottom, the piece of paper:

1. **loses lift as it sinks.** `altitude` is 1 at ground level and falls to 0.15 at `y = 500 × (1 + alt)`, so the height stat defines a ceiling at which lift is still 15 %.
2. **is capped in how much lift it can get from speed** — `Math.min(vx, 75)` — and in lift itself: `12 × (1 + glide)` m/s².
3. **dives 24 m/s² harder** while the pointer has been held longer than 0.18 s (`diving`), on top of gravity `−9.8`.
4. **converts descent into forward speed** only while `vy < 0`, at `(.15 + dive)` per second.
5. **bleeds speed** at `5.5 %/s`, cut by `(1 − drag)` and `(1 − dur)` — two stats that multiply the same term rather than adding.
6. **is pulled back to the cap** with a stiff `0.8` per second whenever it is over `speedLimit(s)`.

Note that `vy` is multiplied by `(1 − .6 × dt)` every step, whatever happens: the vertical axis has a drag term the horizontal axis does not share.

## regionImpulse: +6 %, capped at +120, never past 1.08×

```js
export function regionImpulse(vx, s) {
  const gain = Math.min(120, Math.max(0, vx * .06));
  return Math.min(vx + gain, Math.max(vx, speedLimit(s) * 1.08));
}
```

Crossing into a new zone (the banner reads `NN / 85 · name · tailwind`) pays 6 % of the current speed, at most **120 m/s**, and the result is clamped to `1.08 × speedLimit`. That `1.08` ceiling is the same margin `gustVelocity` uses, and it is written so it can never slow the plane down: `Math.max(vx, …)`.

## gustVelocity: the gust ring is quality × speed × perfect

```js
export function gustVelocity(vx, s, quality, perfect) {
  const gain = 5 * quality * (1 + s.gustF) * (1 + vx / 600) * (perfect ? 1.3 : 1);
  return Math.min(vx + gain, Math.max(vx, speedLimit(s) * 1.08));
}
```

The call site passes `quality = perfect ? 1.8 + s.perf : 1`, so a clean pass through the ring centre starts at quality **1.8** (plus the 완벽 보너스 stat) and then gets the ×1.3 `perfect` bonus; a pass clipped off-centre is quality 1 with no bonus. In both cases the gain scales with how fast you already are (`1 + vx/600`). At `vx = 60 m/s`, a perfect ring with no upgrades is `5 × 1.8 × 1.1 × 1.3 ≈ 12.9` m/s; the same ring clipped off-centre adds 5.5 m/s. Both are still clamped at 1.08× the cap.

## distanceReward: why the /8 and the /5000

```js
export const distanceReward = (distance, s) => {
  const adjusted = distance / REGION_LENGTH_SCALE;
  return Math.round(adjusted * .25 * (1 + s.distM) * (1 + adjusted / 5000));
};
```

Distance coins are `0.25` per scaled metre, times `(1 + distM)`, and then a soft multiplier `(1 + adjusted / 5000)` that grows by 20 % at 1,000 scaled metres and 100 % at 5,000. The `/8` is the same region scale from the top of the file — the reward is computed in the original 17-area units while the flight is measured in the 85-zone ones.

## What the file is not

There is no randomness in it. Every random draw (gust spacing, coin clusters, birds) happens in the flight loop and then calls one of these functions with the numbers it rolled. There are no timers, no DOM, no ad calls. That is why the file is testable in isolation — the repository ships `tests/flight-balance.test.js` next to it — and why the same 29 lines can sit under an Android WebView build and an iOS one.

I build free, small Android apps alone in Korea; **종이비행기 날리기** is on Google Play (com.cho.skywing, Korean store, free, no in-app purchases). If you want the earlier posts on the price curve or the star formula, they are on this profile.
