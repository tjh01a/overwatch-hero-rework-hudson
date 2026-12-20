# Overwatch Hero Rework Plan · Hudson

[简体中文](README.md) ｜ **English**

> **Unofficial · Fan-made**: a player-created game design concept, not official Blizzard content.
>
> `unofficial` `fan-made` `game-design` `overwatch` `hero-rework`

---

## 1. Rework Proposal

### 1.1 Direction

Hudson's pain point: as a new hero, his **ultimate is too weak** — it does not feel like a Damage hero's ultimate. On top of that, the hero was originally designed as a support and later switched to the Damage role, which makes the weak ultimate feel out of place.

This rework targets that weakness:

- **Weatherproof (Right-click)**: closing the umbrella fires one shotgun shot along the crosshair, giving Hudson the finishing power he currently lacks.
- **Lights Out (Ultimate)**: after casting, Hudson's left hand draws a pistol to pair with his right-hand pistol into dual pistols that fire alternately; each hit stacks bonus attack speed, movement speed, and reload speed — the more he hits, the faster he goes, so the ultimate brings both control and damage.

### 1.2 Change Summary

| Item | Live | After rework | Design rationale |
| --- | --- | --- | --- |
| Weatherproof (Right-click) | Opens an unbreakable umbrella that knocks back enemies and blocks damage | Keeps the live effects; **while closing the umbrella, fires one shotgun shot along the crosshair**; the bullet and its damage both **reuse the primary attack "Interrogator"**; the umbrella lasts **0–2 s**, and the shot fires by default when the ability ends (umbrella closes) — **manually cancelling the ability fires the shot sooner** | Inspired by the shotgun umbrella from *Kingsman*; increases Hudson's finishing power |
| Lights Out (Ultimate) | Fires an explosive that shrouds enemies in darkness and limits their vision, while granting +30% attack speed, +50% reload speed, and +50% movement speed (lasts 7.7 s) | After the umbrella fires the smoke grenade, his left hand draws a pistol to form **dual pistols** with the right one; they fire alternately (sharing a 10-round magazine); **each hit stacks a buff**: +15% movement speed / attack speed / reload speed, starting from 0, cap 100% (reload speed cap 20%); no hit for 1 s → decays 10% per second, a hit within 1 s refreshes the state, 6 consecutive hits reach the max buff; other abilities are disabled meanwhile; press Q again to end early — the enemy blind stays, Hudson's own buff linearly fades to 0 in 2 s | Raises Hudson's damage output after casting, fixes the clunky ultimate and its low damage, so the ultimate is no longer control-only |
| Everything else | Interrogator (weapon), High Line, Roughhouse, passives, perks | Unchanged | — |

### 1.3 Ability-by-Ability Details

#### ① Weatherproof (Right-click, reworked)

- **Live**: Opens an unbreakable umbrella that knocks back enemies and blocks damage (duration 2 s, range 6 m, damage 10, knockback 10 m/s, cooldown 8 s).
- **After rework**:
  - **Animation**: while closing the umbrella, fires one shotgun shot along the crosshair.
  - **Bullet and damage**: the bullet reuses the hero's primary attack, and the damage also reuses the primary attack — i.e. "Interrogator": 68 damage per volley, 4 pellets per volley, 2° spread, 15–25 m falloff range.
  - **Duration**: the umbrella lasts **0–2 s**; by default the shot fires when the ability is cancelled (umbrella closes); **manually cancelling the ability fires the shot sooner**.
- **Inspiration**: The shotgun umbrella from *Kingsman*.
- **What it solves**: Increases Hudson's finishing power.

**Demo:**

![Weatherproof rework concept: umbrella blocks damage, and closing it fires a shotgun shot along the crosshair](images/demo/demo-weatherproof-01.webp)

#### ② Lights Out (Ultimate, reworked)

- **Live**: Fires an explosive that shrouds enemies in darkness and limits their vision, while immediately granting +30% attack speed, +50% reload speed, and +50% movement speed (lasts 7.7 s; damage 50, knockback 3 m/s, radius 12 m).
- **After rework**:
  - **Animation**: after the original animation's umbrella fires the smoke grenade, Hudson's left hand draws a pistol from his waist, pairing with the right-hand pistol into dual pistols; pressing the primary fire button (LMB) makes the pistols fire alternately left and right.
  - **Dual pistols**: the two pistols **share a 10-round magazine** and fire alternately.
  - **Hit-stacking buff**: each bullet that hits adds one stack, granting **+15% movement speed, attack speed, and reload speed** — the more he hits, the faster he fires and moves.
    - **Starting value**: during the ultimate, the attack speed, movement speed, and reload speed bonuses start at **0** (unlike live, which grants them immediately on cast).
    - **Caps**: **100%**; **reload speed is capped at 20%**.
    - **Reaching the cap**: with good aim, **6 consecutive hits** reach the maximum buff.
    - **Decay and refresh**: **no hit within 1 second** → the buff starts decaying at **−10% per second**; **hitting again within 1 second** refreshes the state (restarts the timer).
  - **Ability lockout**: while dual-wielding, Hudson's **other abilities are disabled**.
  - **Early cancel**: the ultimate can be **ended early by pressing Q again**.
    - After ending, the **blind applied to enemies does not disappear** (it is a debuff on enemies).
    - Hudson's own buff **linearly fades to 0 over 2 seconds**, returning to the default state.
- **What it solves**: Raises Hudson's damage output after casting, fixes the clunky ultimate and its low damage output, so the ultimate is no longer control-only without damage.

**Demo:**

![Lights Out rework concept: left hand draws a pistol to form dual pistols that fire alternately](images/demo/demo-lights-out-01.webp)

### 1.4 What Stays Unchanged

- Interrogator (weapon), High Line, Roughhouse, passives, and existing perks stay at their live values.

---

## 2. Live Kit Data

> Values come from in-game ability panel screenshots.

| Item | Live value | Evidence |
| --- | --- | --- |
| **Interrogator (Primary Fire)** | Ammo 10; reload 1.5 s; primary fire mode; tags: Hitscan / Weak Crit; 68 damage per volley; 2° spread; 15–25 m falloff range; 4 pellets per volley | [evidence-interrogator-01.png](images/evidence/evidence-interrogator-01.png), [first-person view](images/evidence/evidence-interrogator-fpv-01.png) |
| **Weatherproof (Right-click)** | Cooldown 8 s; tags: Channeled / Intrusible Ability / Strong Barrier; duration 2 s; damage 10; knockback 10 m/s; range 6 m | [evidence-weatherproof-01.png](images/evidence/evidence-weatherproof-01.png) |
| **Lights Out (Ultimate)** | Tags: Area Effect / Cleansable / Reload / Speed Cap / Transform / Delayed Projectile; duration 7.7 s; max vision distance 10 m; personal buffs: +30% attack speed / +50% reload speed / +50% movement speed; damage 50; knockback 3 m/s; radius 12.0 m; projectile: hero size 0.28 m, environment size 0.10 m, speed 35 m | [evidence-lights-out-01.png](images/evidence/evidence-lights-out-01.png) |

---

- Overwatch and all related characters, images, and trademarks are the property of Blizzard Entertainment.

*Author: tangjunhao*