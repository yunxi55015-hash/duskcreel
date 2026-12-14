# Duskcreel 🎣

A tiny, dependency-free browser fishing game about casting into the last light.
Charge your cast, time the bite, manage line tension while a fish surges,
fill a twelve-species collection log, and spend your earnings on better tackle.

**Play it:** open [`index.html`](index.html) in any modern browser. That's it —
no build step, no server, no account, no network requests. Progress is saved
locally in your browser (`localStorage`).

![Genre](https://img.shields.io/badge/genre-fishing-blue)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

## Features

- **4 fishing spots** — Old Dock, Reed Bend, The Deep Pool, and Falls Run,
  each with its own species mix and mood.
- **12 species to collect** — from the humble Common Dace to the rare
  Moonfish and the heavyweight Old Sturgeon. The collection log tracks
  counts and personal-best weights.
- **Charge-cast mechanic** — hold to charge an oscillating power meter,
  release to throw. Longer casts reach deeper water.
- **Bite timing** — nibbles tease you first; when the bobber plunges you
  have a split second to strike.
- **Line-tension fights** — hold to reel, release to ease tension. Fish
  surge without warning: keep reeling through a surge and the line snaps.
- **Tackle shop** — every catch sells automatically for coins. Buy a carbon
  rod, braided line, glow bait, and a smooth reel; upgrades are permanent.
- **Hand-drawn dusk scene** — a single `<canvas>`: gradient sky, twinkling
  stars, a low sun glittering on the water, reeds, ripples, and a rod that
  bends with tension. No image assets at all.
- **Persistent save** — coins, collection, and upgrades survive reloads.
  A reset button starts a fresh evening.

## How to play

1. **Pick a spot** using the buttons above the water.
2. **Hold** the cast button (or hold `Space`, or press-and-hold the water)
   to charge the power meter, then **release** to cast.
3. **Wait** for nibbles… and the real bite. When the message flashes
   **STRIKE!**, tap immediately — the window is under a second.
4. **Fight:** hold to reel the fish in. Watch the tension meter: if it
   maxes out, the line snaps and the fish escapes. When the fish surges,
   release and let tension fall, then reel again while it tires.
5. **Sell & upgrade:** landed fish become coins automatically. Spend them
   in the tackle shop and hunt the rare species at each spot.

### Controls

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Charge cast | Press and hold button or water | Hold `Space` |
| Cast | Release | Release `Space` |
| Strike (hook the bite) | Tap | Tap `Space` |
| Reel in | Hold | Hold `Space` |
| Ease tension | Release | Release `Space` |

## Run it

```bash
# Option 1: just open the file
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows

# Option 2: serve it (any static server works)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Requires a modern browser with Canvas and `localStorage`. Works offline
once loaded, and on mobile (touch press-and-hold is supported).

## Project layout

```
duskcreel/
├── index.html   # the entire game: markup, styles, and logic in one file
├── README.md
├── LICENSE      # MIT
└── .gitignore
```

The game is intentionally a single self-contained HTML file so it can be
shared, embedded, or hosted anywhere static files are served (GitHub Pages,
Netlify, Cloudflare Pages, a USB stick…). Species, spots, and upgrades are
plain data tables at the top of the script — adding a fish or a spot is a
one-line change.

## 中文说明

《Duskcreel》是一款零依赖的浏览器钓鱼小游戏：在黄昏的水边抛竿，
等鱼咬钩的瞬间提竿，再在鱼挣扎时控制鱼线张力把鱼遛上岸。

- **4 个钓点**：旧码头、芦苇湾、深潭、瀑布急流，各有不同的鱼种分布。
- **12 种鱼**可收集，图鉴会记录每种鱼的捕获次数和最大重量，
  从常见的雅罗鱼到稀有的月光鱼、沉重的老鲟鱼。
- **蓄力抛竿**：按住蓄力、松开抛竿，抛得越远越接近深水区。
- **咬钩时机**：先有试探的小动静，浮漂猛沉时要在不到一秒内提竿。
- **张力搏鱼**：按住收线、松开泄力；鱼会突然发力冲刺，
  张力拉满就会断线跑鱼。
- **渔具店**：钓到的鱼自动卖成金币，可购买碳素竿、大力马线、
  夜光饵和顺滑渔轮，升级永久保留。
- **玩法**：选钓点 → 按住空格/按钮蓄力 → 松开抛竿 → 咬钩瞬间点按提竿
  → 按住收线并控制张力。进度保存在浏览器本地，无需账号和网络。

直接用浏览器打开 `index.html` 即可游玩，也可用任意静态服务器托管。

## License

[MIT](LICENSE) © xike
