<img src="assets/banner.svg" width="100%" alt="Christian Angelov, C++ game engine programmer: animation, rendering, physics, AI, tools"/>

I design and build game engines. **Pace** is my own engine and open-city game: more than 150,000 lines of code, 80,000 of them C++20, built in 16 days and growing every day. **ChessVision** is my own product: a chess engine that plays like a human, with paying subscribers. Both are solo work, designed, built and shipped by me.

**Open to remote work:** engine, gameplay, animation and tools programming. Junior roles, internships and contract.

<p>
  <a href="mailto:christianangelovv@gmail.com"><b>Email me</b></a> ·
  <a href="https://chessvision.cc"><b>chessvision.cc</b></a>
</p>

---

## Pace Engine

A complete third-person open-city game on an engine I wrote myself, with no Unreal and no Unity underneath: C++20, SDL3 and SDL_GPU (Metal). Walk, sprint, vault, climb, take cover, shoot and drive through a living city, with a character who moves on real motion capture.

<p align="center">
  <img src="assets/pace/robbery.gif" width="100%" alt="A liquor store robbery in Pace: the clerk fills the bag, then an escape up a fire escape and over the roofs with the police behind"/>
  <br/><sub>A liquor store robbery, played in the engine: the till, the fire escape, then over the roofs with the police behind you</sub>
</p>

<table>
  <tr>
    <td align="center" width="25%"><h3>150,000+</h3>lines of code, 80,000 of them C++20</td>
    <td align="center" width="25%"><h3>~700</h3>commits in the first 16 days</td>
    <td align="center" width="25%"><h3>1.80 ms</h3>of work per frame, 14 characters on screen</td>
    <td align="center" width="25%"><h3>104</h3>deterministic gameplay tests</td>
  </tr>
</table>

First commit on 7 December 2026. I work solo and direct AI coding agents, and the engine grows every day. The repository is private, and **the source code is available on request**: [email me](mailto:christianangelovv@gmail.com).

<p align="center">
  <img src="assets/pace/driving.gif" width="100%" alt="Driving through Port Calder in Pace: traffic, pedestrians and a corner taken at speed"/>
  <br/><sub>Any car in Port Calder can be driven, through live traffic and street crowds</sub>
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/pace/street.jpg" alt="The player running down a city pavement in Pace"/><br/><sub>On the run after a robbery</sub></td>
    <td width="50%"><img src="assets/pace/city.jpg" alt="Port Calder seen from above"/><br/><sub>Port Calder from above</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/pace/bank-debug.jpg" alt="Bank robbery in Pace with the debug overlay showing tills, vault and camera"/><br/><sub>The bank robbery with the debug overlay on</sub></td>
    <td width="50%"><img src="assets/pace/night.jpg" alt="A street lamp lighting a van at night in Pace"/><br/><sub>Lamp light and shadows at night</sub></td>
  </tr>
</table>

### What is in it

| System | What I built |
|---|---|
| **Animation** | Motion matching over 19 minutes of motion capture (38 with mirrored copies), searched 10 times a second. Inertialized transitions, analytic two-bone IK, foot locking. Vault, mantle, wall-climb and cover systems that fit recorded motion to the level. |
| **Rendering** | Forward renderer on SDL_GPU with shaders compiled at runtime (GLSL → SPIR-V → Metal). HDR and tone mapping, sun and lamp shadows, day and night, fog, GPU skinning, hair strands, decals, particles, SDF text. Frustum and occlusion culling, mesh LODs, KTX2/BC7 textures. |
| **Physics** | Jolt Physics for active ragdolls with joint limits and a muscle at every joint, and for vehicles. Shot reactions go from a flinch to a fall to getting up again. |
| **AI** | NPCs with senses, state machines, cover selection and A* navigation. Guards, police and civilians who react to a bank robbery. |
| **World** | Port Calder, an open city with districts, traffic and street life. Any car can be driven, with a gearbox and a granular engine sound built from real recordings. |
| **Audio** | My own mixer: one-shots and loops, volume groups, ducking, reverb and a limiter. |
| **Tools** | In-game world editor and tuning UI, a profiler, a remote-control protocol for the running game, and 67,000 lines of Python for Blender asset and city tooling. |
| **Testing** | 104 scripted runs feed inputs at a fixed 60 fps and check the numbers that come out. 15 minutes of play replays in 55 seconds. |

### Performance

Measured on an M4 Pro at 3456 × 2234 with 4× anti-aliasing, in the bank scene with 14 characters, an alarm and a gunfight.

| | Before | After |
|---|---|---|
| Work per frame | 3.84 ms | **1.80 ms** |
| Frame rate, uncapped | 233 fps | **329 fps** |
| One motion-matching search | 0.36 ms | **0.06 ms** |

The motion search became 6 times faster by pruning with bounding boxes, and returns bit-identical results: I checked it against 2,890 recorded searches.

<sub>Credits: motion capture from Ubisoft La Forge's LaFAN1 dataset (CC BY-NC-ND 4.0). City buildings from KitBash3D kits. Built on SDL3, Jolt Physics, Dear ImGui, meshoptimizer and bc7enc.</sub>

---

## ChessVision

An innovative chess engine that plays like a person, not like a machine. I designed it meticulously around one idea: **read the opponent, then play like them, only slightly better.** It is a real product, sold by monthly subscription at [chessvision.cc](https://chessvision.cc) for macOS and Windows. I am the founder and the only developer.

```
screen → board → pieces → legal game state → Stockfish → human-play model → overlay
```

- **It reads the opponent.** One rating-to-accuracy curve runs both ways: it estimates the opponent's strength from their own moves, and its own strength from the moves it plays.
- **It plays at their level, plus a little.** A stochastic policy over Stockfish's candidate moves (softmax over regret, opponent-adaptive risk) picks the move a slightly stronger human would find, with small natural slips in the right places.
- **It thinks like a person.** A think-time model decides how long a human would spend on each move, paced to the clock.
- **Nothing was set by feel.** Every constant in the model was tuned by self-play.
- **It sees the board itself.** Real-time computer vision finds the board on any display and reads all 64 squares, then rebuilds a legal game from noisy frames: a change counts only if it is a legal move.
- **It is a whole product.** 15,000 lines of Python in 327 commits: packaging for two platforms, auto-update, accounts, and billing with Supabase and Stripe.

---

## More work

| Project | What it is | Stack |
|---|---|---|
| [KryskataFund](https://github.com/Kryskata-C/KryskataFund) | Crowdfunding platform with payments, my diploma project | ASP.NET Core 8, PostgreSQL, Stripe, Docker, GitHub Actions |
| [Pit Crawler](https://github.com/Kryskata-C/pit-crawler) | Browser action RPG with procedurally generated dungeons, four skills and boss fights | TypeScript, Phaser 3 |
| Nightbill | Shipped iOS app | Swift |

Pace is not my first engine: before it I built a 2D engine on raw OpenGL.

## Experience

| | | |
|---|---|---|
| **NewHope** | Full-Stack Developer: C#/ASP.NET Core, PostgreSQL, Docker | Sep 2025 – present |
| **SoftUni Buditel** | C# Developer Intern | Summer 2024, May – Jun 2025 |
| **Cleverpine** | Software Engineer, one-month engagement | Aug 2024 |
| **Haemimont Games** | Java Developer Intern at a game studio, at 16 | Summer 2023 |

**Education:** B.Sc. Computer Science (English Program), KMUTT, Bangkok, 2026 – 2030.

## Stack

**Languages:** C++20, C#, Python, Java, Swift, GLSL<br/>
**Engine:** SDL3, SDL_GPU, Metal, OpenGL, Jolt Physics, Dear ImGui, CMake, Blender scripting<br/>
**Also:** OpenCV, ASP.NET Core, PostgreSQL, Docker, Git

## Contact

Based in Bangkok (UTC+7), EU citizen, working remotely. Email: [christianangelovv@gmail.com](mailto:christianangelovv@gmail.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kryskata-C/Kryskata-C/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" alt="Contribution graph" src="https://raw.githubusercontent.com/Kryskata-C/Kryskata-C/output/github-contribution-grid-snake.svg">
</picture>
