# 🚀 Space Shooting Game

<div align="center">

![Unity](https://img.shields.io/badge/Unity-6000.3.9f1-black?style=for-the-badge&logo=unity)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Pipeline](https://img.shields.io/badge/Render%20Pipeline-URP%202D-blue?style=for-the-badge)
![Role](https://img.shields.io/badge/Role-Solo%20Developer-orange?style=for-the-badge)

**A 2D side-scrolling arcade space shooter built in Unity 6 (URP 2D), focusing on object pooling, polymorphic enemy AI behaviors, wave-based spawning, and responsive arcade game feel.**

</div>

<!-- Replace with a 30–60s gameplay GIF or YouTube showcase link -->
> 🎬 **Gameplay Demo:** *Add a short gameplay GIF or YouTube video link here.*

---

## ✨ Engineering Highlights

* **Expandable Object Pooling (`ObjectPooler`):** Reuses pooled instances across bullets, enemies, bosses, asteroids, and destruction VFX to avoid repeated runtime `Instantiate`/`Destroy` overhead; auto-expands when capacity is exhausted and pairs with `DestroyWhenAnimationFinished` (Coroutine timed to `Animator` state length) to recycle VFX cleanly.
* **Polymorphic `Enemy` Architecture & Distinct AI Behaviors:** Shared combat, HP reset (`OnEnable`), hit-flash, pooled explosion VFX, and EXP rewards live in the `Enemy` base class (`virtual`/`override`), while 6 subclasses implement unique movement, aiming, and state logic.
* **Global `worldSpeed`-Coupled Gameplay Loop:** Energy-based Boost dynamically scales `GameManager.worldSpeed`, synchronizing multi-layer `ParallaxBackground` scrolling, `ObjectSpawner` wave timers, drifting hazards (`FloatInSpace`), and boss movement adjustments.
* **Data-Driven Weapon & EXP Progression:** `Weapon` / `PhaserWeapon` scales projectile speed, damage, scale, bullet count, and evenly calculated vertical spread from a serialized `List<WeaponStats>`, driven by an exponential EXP curve (`CeilToInt(prev * 1.1f + 15)`).
* **Arcade Game Feel & Polish:** Material-swap hit feedback (`FlashWhite` Coroutine), smooth velocity-facing rotation (`FaceMovementDirection` via `Quaternion.RotateTowards`), pitch-randomized SFX (`AudioManager.PlayModifiedSound`, pitch `0.7–1.3`), HUD status sliders (`UIController`), pause state (`Time.timeScale`), and 4-scene progression flow.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Engine & Language** | Unity 6 (`6000.3.9f1`), C#, URP 2D |
| **Physics & Movement** | Unity Physics 2D (`Rigidbody2D.linearVelocity`, `Collider2D`, `OnCollisionEnter2D` / `OnTriggerEnter2D`) |
| **Animation & VFX** | Unity Animator (14 Animator Controllers), Unity Particle System, SpriteRenderer Material Flash |
| **UI & Audio** | uGUI (Sliders, Pause Panel), TextMeshPro, `AudioSource` with pitch randomization |
| **Core Patterns** | Object Pooling, Inheritance / Polymorphism, Coroutines, Inspector-Configurable Wave & Weapon Data |

---

## 🎮 Gameplay & Controls

Pilot a spaceship through enemy waves and asteroid fields, manage Boost energy to control scrolling pace, collect EXP to upgrade weapon spread and max HP, survive boss encounters, and reach the `LostWhale` to complete the stage.

| Input | Action |
| :--- | :--- |
| `W A S D` / `Arrow Keys` | Move ship (normalized 8-directional `Rigidbody2D` movement) |
| `Left Click` | Fire `PhaserWeapon` |
| `Space` / `Left Alt` (Hold) | Activate Boost (consumes Energy, scales `worldSpeed` 1x → 7x, auto-regenerates on release) |
| `Escape` | Toggle Pause (`Time.timeScale` 0 / 1) |

---

## 👾 Enemy, Boss & Obstacle Systems

| Entity | Base Class | Behavior & Mechanics |
| :--- | :--- | :--- |
| **`Beetlemorph`** | `Enemy` | Procedural **sine-wave oscillation** (`Mathf.Sin(timer * frequency) * amplitude`) with randomized frequency, amplitude, speed, and sprite variant. |
| **`Locustmorph`** | `Enemy` | Two-phase enemy: drifts vertically bouncing off screen bounds, then swaps sprite and enters a high-speed **Charge** once HP drops to `<= 50%`. |
| **`SquidMorph`** | `Enemy` | Continuously rotates to face the player (`Mathf.Atan2`) and launches a pooled `SquidCritter` every `2s` along its forward vector. |
| **`SquidCritter`** | `Enemy` | Launched with an initial directional burst (`Launch(dir, speed, duration)`), then transitions into **homing pursuit** (`Vector3.MoveTowards`) while aiming at the player. |
| **`Boss1`** | `Enemy` | Triggered from `Boss1Pool` when `critterCounter > 10`. Alternates timed **Patrol** and **Charge** states based on player X-position, adapts to player Boost, and destroys `Asteroid` obstacles on impact. |
| **`Boss2`** | `Enemy` | Screen-boundary state boss oscillating between slow vertical drift (`Idle`) and high-speed horizontal passes (`Charge`) based on X-thresholds. |
| **`Critter1`** | `MonoBehaviour` | Wanders between randomized screen waypoints with smooth `Quaternion.RotateTowards`; destroyed by bullets (`Zapped` VFX) or player contact (`Burn` VFX), incrementing the Boss 1 spawn counter. |
| **`Asteroid`** | `MonoBehaviour` | Physics-driven obstacle with randomized scale (`0.5x–1.5x`), velocity, and sprite; takes 5 hits, flashes on impact, and grants EXP only when destroyed by the player (not bosses). |
| **`Whale` / `LostWhale`** | `MonoBehaviour` | Ambient drifting space creature; triggering `LostWhale` transitions to `Level 1 Complete`. |

---

## 🏗️ Core Architecture Overview

* **Wave Spawner (`ObjectSpawner`):** Runs through a configurable list of `Wave` definitions (each referencing an `ObjectPooler`, `SpawnInterval`, and `objectPerWave`) scaled by `GameManager.adjustedWorldSpeed` and spawning within `minPos`/`maxPos` bounds.
* **Multi-Layer Parallax Scrolling (`ParallaxBackground` & `MenuParallax`):** Loops layered background sprites seamlessly based on `sprite.texture.width / sprite.pixelsPerUnit`, driven dynamically by `GameManager.worldSpeed` in gameplay and independently in the main menu.
* **Expandable Weapon Spread (`Weapon` → `PhaserWeapon`):** Computes symmetric vertical bullet offsets (`yPos = center - range/2 + i * spacing`) and applies per-level bullet speed, damage, and scale from `List<WeaponStats>`.
* **Scene & UI Flow (`GameManager`, `MenuManager`, `UIController`):** Manages 4 scenes (`MainMenu`, `Level1`, `Level 1 Complete`, `GameOver`), delayed Game Over transition via Coroutine, Pause menu, and live HP / Energy / EXP sliders.

---

## 📁 Project Structure

```text
Assets/
├── Animations/                 # 14 Animator Controllers & clips (player, bosses, explosions, hit VFX)
├── Art/                        # 2D sprites & layered parallax space backgrounds
├── Audio/                      # SFX clips & Master.mixer
├── Prefabs/                    # 23 prefabs (player, enemies, bosses, bullets, pooled VFX)
├── Resources/                  # Hit-flash material (Materials/mWhite)
├── Scenes/
│   ├── MainMenu.unity
│   ├── Level1.unity
│   ├── Level 1 Complete.unity
│   └── GameOver.unity
└── Script/
    ├── Enemies/                # Enemy (base), Beetlemorph, Locustmorph, SquidMorph, SquidCritter, Boss1, Boss2, Critter1
    ├── Weapons/                # Weapon (base), PhaserWeapon, PhaserBullet
    ├── Obstacles/              # Asteroid, Whale, LostWhale
    ├── MenuScene/              # MenuManager, MenuParallax
    ├── Utils/                  # FlashWhite, FloatInSpace, FaceMovementDirection, DestroyWhenAnimationFinished
    ├── GameManager.cs
    ├── PlayerController.cs
    ├── UIController.cs
    ├── AudioManager.cs
    ├── ObjectPooler.cs
    ├── ObjectSpawner.cs
    └── ParallaxBackground.cs
```

---

## 🚀 Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/Towie1206/Space_Shooting_Game.git
   ```
2. Open the project folder in **Unity Hub** using **Unity 6 (`6000.3.9f1`)** or newer.
3. Open `Assets/Scenes/MainMenu.unity` (or `Assets/Scenes/Level1.unity` to jump directly into gameplay) and press **Play**.

---

## 🔧 Technical Reflections (Planned Refactors)

This was my earlier 2D Unity project before adopting stricter decoupled architectures in later projects (*Last Shift*, *Gut Feeling*). If refactoring for production scale, I would:
* Replace `Singleton` / `GameObject.Find(...)` pool lookups with serialized references, Dependency Injection, and C# `event` / `Action` decoupling (eliminating tight coupling between `PlayerController`, `UIController`, and `Enemy`).
* Upgrade `ObjectPooler` from linear `List<GameObject>` scanning to `Queue<GameObject>` or Unity's `UnityEngine.Pool.ObjectPool<T>` for O(1) retrieval.
* Replace `Resources.Load` and `.material` swapping in `FlashWhite` with a serialized reference / `MaterialPropertyBlock` and cached `WaitForSeconds` instances to avoid per-hit allocations.

---

## 👤 Author

**Nguyen Cong Bang** — Unity / C# Gameplay Developer  
GitHub: [@Towie1206](https://github.com/Towie1206) • Itch.io: [towie1206.itch.io](https://towie1206.itch.io)
