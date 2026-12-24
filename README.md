# 🎋 KyBamboo.github.io

**Small, fast, hand-built.**
Source for my personal site, a home base for the things I build: free CAD in your browser, games and tools that each fit in one HTML file, native Windows software, and RF & hardware.

🔗 **Live:** <https://kybamboo.github.io>

## What's here

| Path | What it is |
|---|---|
| `index.html` | The whole home page. One file, no build step, no frameworks, no external requests. |
| `shots/` | Card screenshots, one per project (800 × 500 JPG). |

The page is light by default and switches to dark if the visitor's system asks for it.

## CAD

| Project | What it is | |
|---|---|---|
| 📐 TarazedCad | Free and easy parametric 3D CAD on its own kernel: in your browser with nothing to install, or as a Windows program | [Open](https://tarazedcad.com/) · [Download](https://github.com/KyBamboo/TarazedCad/releases/latest) · [Source](https://github.com/KyBamboo/TarazedCad) |

## The projects on the page

Every project below is a single HTML file in its own repo. **Play** opens it from that repo's GitHub Pages site. **Source** is the repo.

| Project | What it is | |
|---|---|---|
| 🚀 Shuttle-64 | Fly the shuttle home, hit the runway flat out, and see how far the wreckage goes | [Play](https://kybamboo.github.io/Shuttle-64/) · [Source](https://github.com/KyBamboo/Shuttle-64) |
| 💎 Crystal Front | 3D real-time strategy with enemy commanders that learn from your matches | [Play](https://kybamboo.github.io/Crystal-Front/) · [Source](https://github.com/KyBamboo/Crystal-Front) |
| 🪂 JUMPMASTER | Behind-the-lines airborne commando: jump, hit the objective, make the exfil | [Play](https://kybamboo.github.io/JUMPMASTER/) · [Source](https://github.com/KyBamboo/JUMPMASTER) |
| 🐱 Grinder | A cat in a 1917 biplane grinds Catville's evil birds into feather dust, propeller first | [Play](https://kybamboo.github.io/Grinder/) · [Source](https://github.com/KyBamboo/Grinder) |
| ♚ Six Kings | Chess for two to six players on one board; every seat a person or an AI | [Play](https://kybamboo.github.io/SixKings/) · [Source](https://github.com/KyBamboo/SixKings) |
| 🚩 FLAGFALL | Hidden-rank strategy: every piece is a secret until it fights | [Play](https://kybamboo.github.io/FLAGFALL/) · [Source](https://github.com/KyBamboo/FLAGFALL) |
| 🛬 Carrier Trap | 3D carrier landing: fly the ball, catch the wire, get graded by the LSO | [Play](https://kybamboo.github.io/Carrier-Trap/) · [Source](https://github.com/KyBamboo/Carrier-Trap) |
| 🐦 Tippet Bird | 3D bird racing through rings across a small town | [Play](https://kybamboo.github.io/Tippet-Bird/) · [Source](https://github.com/KyBamboo/Tippet-Bird) |
| 🛰️ Vector Lander | Land an Apollo-style lander on seven worlds, in vector wireframe | [Play](https://kybamboo.github.io/Vector-Lander/) · [Source](https://github.com/KyBamboo/Vector-Lander) |
| ⛏️ SINKHOLE | Dig holes, trap robots, grab every gold bar | [Play](https://kybamboo.github.io/SINKHOLE/) · [Source](https://github.com/KyBamboo/SINKHOLE) |
| ✈️ Updraft | A paper plane gliding through a twelve-room house | [Play](https://kybamboo.github.io/Updraft/) · [Source](https://github.com/KyBamboo/Updraft) |
| 📰 The Paper Route | Deliver the morning paper on one street, Monday to Sunday | [Play](https://kybamboo.github.io/The-Paper-Route/) · [Source](https://github.com/KyBamboo/The-Paper-Route) |
| 🧮 CalcBoy | 123 engineering calculators in one file: RF, telemetry, antennas, power, digital and flight | [Open](https://kybamboo.github.io/CalcBoy/calcboy.html) · [Source](https://github.com/KyBamboo/CalcBoy) |
| 📡 IRIG Ch. 4 Matrix Editor | Builds an IRIG 106 Chapter 4 PCM matrix from symbols and sample rates, wasting the least bit rate | [Open](https://kybamboo.github.io/IRIG-Ch4-Matrix-Editor/) · [Source](https://github.com/KyBamboo/IRIG-Ch4-Matrix-Editor) |
| 🔌 Null Modem | Serial terminal that also sends files and folders over the same cable, every byte checked | [Open](https://kybamboo.github.io/Null-Modem/) · [Source](https://github.com/KyBamboo/Null-Modem) |
| 🏭 Rocket Factory | Training game: how a sounding rocket is built, tested, launched and heard from | [Open](https://kybamboo.github.io/Rocket-Factory/Rocket_Factory.html) · [Source](https://github.com/KyBamboo/Rocket-Factory) |
| 📻 Hoist | Flashcards and practice exams for FCC commercial and amateur radio licenses | [Open](https://kybamboo.github.io/Hoist/Hoist.html) · [Source](https://github.com/KyBamboo/Hoist) |
| 📈 Helios | Stock charts with 13 studies and 251 moving averages; bring a free data key or your own Yahoo relay | [Open](https://kybamboo.github.io/Helios-Web/) · [Source](https://github.com/KyBamboo/Helios-Web) |

## Native software

| Project | What it is | |
|---|---|---|
| 🎬 GVG Player | Windows video, music, picture and 3D model player in C, with its own decoders; one ~7 MB `gvg.exe`, no C runtime | [Source](https://github.com/KyBamboo/GVG-Video-Player) |
| ⏺️ ApexRec | Windows screen and audio recorder in one managed exe, on its own C# encoders ([ApexCodec](https://github.com/KyBamboo/ApexCodec)) | [Source](https://github.com/KyBamboo/ApexRec) |

## Adding a project

1. **Name the game file `index.html` and turn on Pages in its repo.** Settings → Pages → Deploy from a branch → `main` / `(root)` → Save. Its Play link is then `https://kybamboo.github.io/<Repo-Name>/`. Match the repo name's capitalization exactly.
2. **Add a screenshot** to `shots/`: 16:10, 800 × 500, JPG, under about 70 KB.
3. **Copy a card** in `index.html` (any `<article class="card media">` block), then change the image, title, text, chips and both links.

Cards without a screenshot (the Forge and RF & Hardware sections) use a plain `<article class="card">`. A wide card with the screenshot on the left, like TarazedCad's or GVG Player's, is `<article class="card media feature">`.

## Contact

[CaptainKyBoy@gmail.com](mailto:CaptainKyBoy@gmail.com)
