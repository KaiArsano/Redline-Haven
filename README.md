# Redline Haven — Full Game Specification & README

**Version 1.0 (working title)** · Dec 27, 2026 · `@Muhammad Uzair`

> **Single-player, offline, teen-rated open-world action-racing-empire game** combining a gang story, full racing mechanics, and a gathering/crafting/business sandbox—built on **Godot 4.8**, **Rust**, **C++**, and **Blender 5.2 LTS** (`bpy`).

---

## Table of Contents

1. [Read Me First](#1-read-me-first)
2. [World, Story, and Characters](#2-world-story-and-characters)
3. [On Foot, Gang Life, and Police](#3-on-foot-gang-life-and-police)
4. [Driving, Tuning, and Racing](#4-driving-tuning-and-racing)
5. [Gathering, Crafting, and Empire Sandbox](#5-gathering-crafting-and-empire-sandbox)
6. [Systems, Economy, and Progression](#6-systems-economy-and-progression)
7. [Architecture: Godot, Rust, C++, and Blender](#7-architecture-godot-rust-c-and-blender)
8. [UI, Audio, Accessibility, and Save Data](#8-ui-audio-accessibility-and-save-data)
9. [Content Pipeline, QA, Licensing, and Roadmap](#9-content-pipeline-qa-licensing-and-roadmap)

---

## 1. Read Me First

**Redline Haven** joins three pillars into one offline single-player experience: a teen-rated gang story, a full racing game, and a sandbox where you gather, craft, and build an empire.

### 1.1 The Pitch in One Line
You arrive in a harbor city with one broken car, and you win it back from a corporation by racing, building a crew, and running your own businesses.

### 1.2 Inspirations & Differentiation

| Inspiration | What We Borrow (Idea Only) | What We Do Differently |
| :--- | :--- | :--- |
| Open-city crime games | Walk, drive, missions, police chases, living city | No gore, no sex, no drug use, no killing civilians as a goal |
| Kart racers | Power-ups, drifting boost, friendly chaos | Gadgets from track crates/crafting; Arcade events only |
| Simulation racers | Tuning, tire grip, licenses, clean driving | Sim-style physics is optional, not forced |
| Street-racing games | Night races, police heat, visual mods | Heat links directly to gang story and businesses |
| Festival racers | Open roads, seasons, road-trip events | Events rotate with the in-game calendar |
| Sandbox MMO RPGs | Gathering, crafting, gear tiers, economy | Single-player only; NPC traders run the economy |

*All names, characters, maps, and art must be original. Ideas are borrowed; assets never are.*

### 1.3 Design Pillars
1. **Driving always feels good.** Every other system supports it.
2. **Everything feeds the empire.** Races earn parts, gathering builds cars, missions unlock land.
3. **Choice over grind.** At least three ways to earn anything important.
4. **Teen-friendly.** Exciting, never cruel.
5. **Offline-first.** No servers, no accounts, no microtransactions.

### 1.4 Core Loop

| Time Scale | Player Does | Player Gets |
| :--- | :--- | :--- |
| 30 seconds | Drift, overtake, dodge, pick up resources | Boost, style points, materials |
| 5 minutes | One race, delivery, or gather run | Cash, Rep, parts |
| 30 minutes | Story mission, craft an upgrade | New car tier, new area |
| Many hours | Take over districts, run businesses | Empire and story ending |

### 1.5 Basic Facts

| Item | Decision |
| :--- | :--- |
| Working title | Redline Haven (trademark clearance required before public release) |
| Players | 1 (offline) |
| Target platforms | Windows & Linux first; Steam Deck next; consoles later |
| Camera | Third-person on foot; chase, hood, cockpit, top-back in cars |
| Target rating | ESRB T / PEGI 12–16 |
| Story length | 30–40 hours; 100+ hours with side content |
| Engine | Godot 4.8 |
| Code | Rust (game logic), C++ (performance parts), minimal GDScript (UI glue) |
| Art | Blender 5.2 LTS, automated with Python (`bpy`) |

---

## 2. World, Story, and Characters

Set in **Port Meridian**, a fictional coastal region where **Halcyon Group** is quietly acquiring every road, garage, and dock.

### 2.1 The Story
You play **Rayan Cross** (customizable name and appearance). Your father ran a small garage and died owing debt on suspect paperwork held by Halcyon Group. You start with his old car, one ally, and a locked workshop. To reclaim the garage, you must earn street respect, build a crew, and prove the debt was forged.

### 2.2 Five Acts

| Act | Title | Main Goal | Ends With | Hours |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Cold Start | Rebuild the old car, learn driving & gathering | First win at the Harbor Sprint | 4–6 |
| 2 | Crew Up | Recruit four crew members, open the garage | Rescue of hacker Nia | 6–8 |
| 3 | Turf | Win influence in three districts | Truce or rivalry choice with Iron Jackals | 8–10 |
| 4 | The Paper Trail | Document heists (not cash); evade Halcyon security | Forgery proof recovered | 7–9 |
| 5 | Haven | Grand Meridian race & public reveal | One of three endings | 5–7 |

### 2.3 Endings
* **The Clean Road:** Deliver evidence to a journalist; free the city; crew becomes a legal race team.
* **The Street Crown:** Leverage evidence to seize Halcyon's routes; rule the streets, losing some allies.
* **The Quiet Garage:** Reclaim only the garage for a modest, peaceful life; free play continues.

### 2.4 Main Characters

| Name | Role | Personality | Unlocks |
| :--- | :--- | :--- | :--- |
| Rayan Cross | Protagonist | Stubborn, fair | Everything |
| Mama Dee | Garage elder | Warm, strict | Crafting bench, repairs |
| Jax Morrow | Driving mentor | Calm, dry humor | Racing licenses, drift school |
| Nia Okafor | Hacker | Fast talker, careful | Map intel, heat reduction |
| Bruno Vale | Fixer & trader | Friendly, greedy | Market access, contracts |
| Sunny Park | Scout | Young adult, fearless | Resource map, shortcuts |
| Victor Hale | Halcyon boss | Polite, cold | Main antagonist |
| Captain Imani Reyes | Police captain | Honest, tough | Potential Act 4 ally |

### 2.5 Factions

| Faction | Home | Style | Likes | Dislikes |
| :--- | :--- | :--- | :--- | :--- |
| Iron Jackals | Docks | Heavy trucks, muscle | Strength, honesty | Police help |
| Glass Syndicate | Downtown | Supercars, suits | Money, clean wins | Damage, noise |
| Dust Kings | Badlands | Off-road, buggies | Endurance | City rules |
| Tide Runners | Coast | Tuned imports, boat trailers | Drifting, style | Cheating |
| Halcyon Security | Everywhere | Black SUVs, drones | Order | You |

Reputation runs `-100` (hostile) to `+100` (ally). At `+50`, factions sell special parts; at `-50`, they attack your convoys.

### 2.6 The Map (~8 km × 8 km Playable Land)

| District | Terrain | Road Type | Resources | Danger Tier |
| :--- | :--- | :--- | :--- | :--- |
| Old Harbor | Docks, warehouses | Tight, wet | Scrap, rubber | 1 |
| Saltwind Coast | Beach, cliffs | Flowing curves | Sand glass, salvage | 2 |
| Meridian Downtown | Towers, tunnels | Wide avenues | Electronics | 3 |
| Pinecrest Hills | Forest, hairpins | Narrow mountain | Wood, resin | 2 |
| Rustfield | Factories, rail yards | Mixed | Steel, copper | 3 |
| The Badlands | Desert, canyons | Dirt, jumps | Lithium, rare alloy | 4–5 |
| Halcyon Ring | Private estate & track | Race circuit | Story items | 5 |

### 2.7 Time, Weather, and Seasons
* **Day length:** 48 real minutes by default (configurable: 24, 48, or 96 minutes).
* **Weather:** Clear, cloudy, rain (-25% grip), storm (-35% grip), fog, dust storm.
* **Seasons:** Four 7-day seasons with rotating festivals (Spring drift fest, Summer coast rally, Autumn hill climb, Winter night series).
* **Schedules:** Shops and NPCs follow daily routines.

---

## 3. On Foot, Gang Life, and Police

### 3.1 Movement

| Action | Value | Notes |
| :--- | :--- | :--- |
| Walk | 1.8 m/s | Default indoors |
| Jog | 4.0 m/s | Default outdoors |
| Sprint | 6.5 m/s | 100 stamina, drains 12/s |
| Jump | 1.1 m | 0.1 s coyote time |
| Climb / vault | Up to 2.2 m | Auto on jump near ledge |
| Crouch | 1.2 m/s | Lowers stealth noise |
| Swim | 2.0 m/s | No drowning; pickup after 30 s |

### 3.2 Non-Lethal Action
Defeated targets are stunned, sit down, or flee—never killed.

| Tool | Type | Effect | Unlock |
| :--- | :--- | :--- | :--- |
| Fists & pushes | Melee | 4 s knockdown | Start |
| Wrench / padded bat | Melee | Larger knockback | Act 1 |
| Stun baton | Melee | 3 s stun | Act 2 |
| Beanbag launcher | Ranged | Knockdown | Act 2 |
| Paint marker gun | Ranged | Blinds, tags turf | Act 2 |
| Net launcher | Gadget | Holds 1 target 6 s | Act 3 |
| EMP can | Gadget | Stops vehicle engine 5 s | Act 3 |
| Smoke can | Gadget | Breaks line of sight | Act 1 |

Combat includes a 3-hit light chain, heavy attack, block, and dodge roll (0.3 s i-frames). Telegraphed enemy attacks flash yellow 0.5 s before impact.

### 3.3 Health & Recovery
* 100 HP; regenerates after 6 s out of combat.
* At 0 HP, knock-out transfers you to the nearest safe house for 5% of **carried** cash (stored cash is untouched).
* Vendor food grants minor buffs (e.g., +10% stamina for 10 minutes).

### 3.4 Stealth
Guards use an FOV cone (110°, 20 m day / 12 m night) and audio detection across `Calm → Curious (0–3 s) → Searching → Alert` with an overhead detection meter.

### 3.5 Gang Life
* **Crew:** Up to 6 recruits (`Driver`, `Mechanic`, `Hacker`, `Scout`, `Trader`, `Muscle`).
* **Jobs:** Timed assignments (10–60 in-game minutes). Success = `clamp(50% + 5%*skill - 10%*max(0, danger - skill), 10%, 95%)`.
* **Morale:** 0–100; fair pay raises it, risky failures lower it; below 30 risks departure.
* **Turf:** District influence 0–100; at 60+ yields weekly income and invites rival challenges.

### 3.6 Police & Heat

| Heat | Triggers | Response | Clear Condition |
| :--- | :--- | :--- | :--- |
| 0 | Normal driving | Patrols only | None |
| 1 | Speeding, red lights in sight | 1 patrol car | Pay fine or hide 20 s |
| 2 | Ramming police, observed racing | 2 cars, rare roadblocks | Break sight 30 s |
| 3 | Repeated ramming, heavy damage | 4 cars, spike strips | Break sight 45 s or paint shop |
| 4 | Halcyon mission alarms | Heavy vans, drones | Break sight 60 s or safe house |
| 5 | Story events only | Helicopter, full blocks | Complete mission route |

Capture incurs `Heat × 500` cash fine and temporary impound—vehicles are never permanently lost.

### 3.7 Civilian Safety Rule
Pedestrians automatically leap out of vehicle paths and cannot be harmed, supporting the Teen rating and licensing requirements.

---

## 4. Driving, Tuning, and Racing

* **Physics modes:** `Arcade` (default, forgiving drift assist & boost) and `Sim-Lite` (optional higher slip/load sensitivity).
* **Disciplines:** Street sprints, circuit races, drift trials, point-to-point rallies, hill climbs, convoy escorts, and Grand Meridian championship events.
* **Tuning & Upgrades:** Suspension, gearing, brake bias, turbo/supercharger, tire compounds, aero, livery/decals, and functional gadgets (in Arcade/free-roam events).
* **Garage & Fleet:** Persistent ownership across safe houses; repair/rebuild states tied to crafting materials or cash.

---

## 5. Gathering, Crafting, and Empire Sandbox

* **Resource Tiers:** Tier 1 (scrap, rubber, wood, resin) through Tier 5 (lithium, rare alloy, Halcyon prototypes).
* **Crafting Stations:** Workbench (tools/gadgets), Garage Bay (drivetrain/chassis/aero), Chemistry/Paint Booth (coatings/markers).
* **Businesses:** Repair shops, parts outlets, courier depots, tuning lounges, and convoy routes—each supports upgrades, crew assignment, and passive/active income.
* **Multiple Paths:** Every major unlock (parts, cash, turf, blueprints) is reachable via racing, contracts/gathering, or business/crew management.

---

## 6. Systems, Economy, and Progression

* **Currencies:** Cash (liquid), Safe Cash (protected), Rep (global & per-faction), Influence (per-district).
* **Licenses:** Tiered driving certifications from Jax Morrow unlocking higher-PI championships and clean-racing bonuses.
* **Dynamic Events:** Seasonal calendars, convoy ambushes at low faction rep, and heat-linked Halcyon patrols.

---

## 7. Architecture: Godot, Rust, C++, and Blender

```text
Godot 4.8 (Scene Tree, Rendering, Audio, UI / GDScript glue)
  ├── GDExtension (Rust)  ──▶ Simulation tick, economy, AI state, crew jobs, save schema
  └── GDExtension (C++)   ──▶ Vehicle pace/suspension hot paths, spatial queries, batch VFX
Blender 5.2 LTS + bpy     ──▶ LODs, modular buildings, UV/socket conventions, export to glTF
```

* **Determinism & Tick:** Fixed-timestep simulation in Rust for saves, AI, and economy; C++ reserved for profiled frame-budget hotspots.
* **Data-Driven Content:** JSON/TOML tables for vehicles, parts, factions, weather modifiers, and mission graphs.

---

## 8. UI, Audio, Accessibility, and Save Data

* **UI:** Minimal HUD during driving; diegetic/radial wheels for gadgets and quick repairs; clear heat & influence readouts.
* **Audio:** Procedural/layered engine synthesis, surface-aware tire/footstep foley, dynamic weather beds, and remappable mix buses.
* **Accessibility:** Remappable controls, camera shake/FOV sliders, colorblind-safe telegraphing, subtitles, and adjustable day length/physics assists.
* **Saves:** Local atomic saves with manual + auto slots, schema version migrations, and zero online dependencies.

---

## 9. Content Pipeline, QA, Licensing, and Roadmap

* **Asset & IP Hygiene:** Trademark clearance for *Redline Haven* and *Port Meridian*; strict original geometry/liveries; `bpy` validation scripts for pivot/scale/collision naming.
* **QA Gates:** Automated Rust unit/property tests for economy & crew math; headless soak tests for day/weather cycles; manual frame-time budgets on target GPUs and Steam Deck.
* **Milestones:**
  1. **Vertical Slice:** 1 car, 1 district slice, core driving + 1 sprint + 1 workbench loop.
  2. **Act I–II playable:** Garage rebuild, crew recruitment, basic heat.
  3. **Full Map & Acts III–V:** All 7 districts, businesses, 3 endings.
  4. **Polish & Deck Pass:** Controller/Steam Deck certification, localization & accessibility audit.

---

### Starter Repository Layout

```text
redline-haven/
├── README.md
├── godot/
│   ├── project.godot
│   ├── scenes/
│   └── scripts/          # Minimal GDScript UI glue
├── rust/
│   ├── Cargo.toml
│   └── src/              # Economy, crew, AI, save/load
├── cpp/
│   ├── CMakeLists.txt
│   └── src/              # Performance kernels
├── tools/blender/        # Blender 5.2 LTS bpy exporters & validators
└── data/                 # Cars, parts, factions, missions, weather
```
