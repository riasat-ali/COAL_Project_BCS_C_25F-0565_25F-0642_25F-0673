# Super Mario Engine (16-Bit x86 Assembly)

A 16-bit Real-Mode side-scrolling platform game developed entirely in x86 Assembly language using **NASM** and executed in **DOSBox**. Built as a single 64 KB `.COM` executable (`MARIO.COM`) for **EL2003 – Computer Organization and Assembly Language** (FAST-NUCES, Chiniot-Faisalabad Campus, Fall 2026).

---

## Features

* **Tear-Free VGA Mode 13h Rendering (320×200, 256 Colors):** Dynamically allocates a dedicated 64,000-byte off-screen frame buffer (`INT 21h / AH=48h`) cleared with `REP STOSW` and blitted to `0A000h` via a single `REP MOVSW` per frame.
* **Custom Hardware Interrupts:**
  * **Keyboard (`INT 09h`):** Direct port `60h` scan-code ISR tracking simultaneous key states in a 128-byte lookup table while safely ignoring `E0h`/`E1h` prefixes.
  * **Timer (`INT 08h`):** Reprograms the 8253/8254 PIT to lock the game loop at **30 FPS** while chaining to the original BIOS handler at 18.2 Hz to preserve system timekeeping.
* **8.8 Fixed-Point Physics & Axis-Separated Collision:** Smooth acceleration, braking, friction, sprinting, variable jump-height cutoff, and gravity with horizontal-first tile scanning and AABB entity hitboxes.
* **One-Way Scrolling Camera:** Monotonic viewport scrolling (`camera_x` up to `640`) across a `60×12` tile-mapped World 1-1 (`960×192` world pixels) featuring pipes, pits, staircases, a flagpole, and an end-of-level castle.
* **Enemy AI & Interactive World:**
  * **Goombas:** Patrol with wall reversal and flatten for 1 second (30 frames) when stomped.
  * **Koopa Troopas:** Patrol with cliff-edge detection, retreat into shells on stomp, and slide at high speed when kicked to eliminate other enemies.
  * **Blocks & Power-Ups:** Breakable bricks (Super Mario), coin `?` blocks, rising coin animations, and patrolling Super Mushrooms that upgrade Mario from Small (`HP=1`, `16×16`) to Super (`HP=2`, `16×32`) with 2-second invulnerability blink on damage[cite: 39].
* **32-Bit Scoring & Custom 5×7 Bitmap Font HUD:** Multi-precision (`ADD`/`ADC`) scoring up to `999,999`, 100-coin 1-UP rollover, aerial stomp-chain multipliers, 300-second countdown timer, lives counter, and pixel-drawn heart icons[cite: 39].
* **Jump-Table State Machine & Clean DOS Exit:** Indexed jump table (`state_handlers`) managing Title, Playing, Paused, Dying, Life Lost, Win Sequence, Level Complete, Game Over, and clean restoration of `INT 08h`, `INT 09h`, PIT rate, and `80×25` text mode on exit[cite: 39].

---

## Controls & Debug Keys

| Key | Scan Code | Action |
| :--- | :--- | :--- |
| **Left / Right Arrow** | `4Bh` / `4Dh` | Move Mario left or right |
| **Left Shift** | `2Ah` | Hold while moving to sprint (`2.5 px/frame`) |
| **Spacebar** | `39h` | Jump (release early for short hop, hold for full jump) |
| **Up / Down Arrow** | `48h` / `50h` | Navigate Title Screen menu (`START GAME` / `EXIT`) |
| **Enter** | `1Ch` | Confirm selection / Return to Title from end screens |
| **P** | `19h` | Pause / Resume gameplay |
| **Esc** | `01h` | Return to Title Screen (or exit to DOS from Title) |
| **C** *(Debug)* | `2Eh` | Set coin counter to `99` (to test 100-coin 1-UP rollover) |
| **T** *(Debug)* | `14h` | Set countdown clock to `5` seconds (to test time-out) |
| **M** *(Debug)* | `32h` | Toggle between Small Mario (`16×16`) and Super Mario (`16×32`) |

---

## Repository Structure

```text
├── src/
│   └── MARIO.asm       # Complete 15-module x86 Assembly source code
├── MARIO.COM           # Pre-assembled 16-bit DOS executable
└── README.md           # Project documentation and build instructions
│   └── MARIO.asm       # Complete 15-module x86 Assembly source code
├── MARIO.COM           # Pre-assembled 16-bit DOS executable
└── README.md           # Project documentation and build instructions
