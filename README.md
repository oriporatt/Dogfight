# Dogfight — Air Battles

A local multiplayer WW1 biplane dogfight game. 2–4 players share one keyboard.  
Single HTML file, no dependencies, runs in any browser.

---

## How to play

Open `index.html` in a browser. Select the number of players, read the instructions screen, then press **Enter** or **Space** to start.

Each player has a flag on their base building. Every bullet hit and every crash lowers your flag. When the flag hits the ground you are out. Last plane flying wins the round.

---

## Controls

| | Turn CCW / Nose up | Engine / Fire | Turn CW / Nose down |
|---|---|---|---|
| **Player 1** (blue, flies right) | `Z` | `X` | `C` |
| **Player 2** (yellow, flies left) | `B` | `N` | `M` |
| **Player 3** (red, flies left) | `←` | `↓` | `→` |
| **Player 4** (green, flies right) | `Num 1` | `Num 2` | `Num 3` |

**On the ground:** press the fire key to start the engine. The plane accelerates and takes off automatically once it reaches takeoff speed.

**In the air:** the engine is locked at full throttle and cannot be cut.  
- Fire key → shoots  
- Left/right keys → pitch the nose up or down  
- Releasing both keys holds the current pitch angle

Pitch direction is relative to the plane's facing direction:
- Right-facing planes: left key = nose up, right key = nose down  
- Left-facing planes: left key = nose down, right key = nose up (naturally mirrored)

---

## Flight model

### Speed & thrust
The engine provides constant full thrust along the heading. Gravity acts downward at all times. When climbing steeply, gravity bleeds speed; when diving, gravity adds speed. There is no thrust reduction — energy management comes entirely from pitch angle.

### Lateral damping
The plane flies where it points, not where momentum carries it. Sideways velocity is damped each frame so the plane behaves like a WW1 biplane on rails rather than drifting like a spaceship.

### Loops
Full 360° loops are possible in both directions. A successful loop requires enough entry speed to carry the plane through the top. Too slow at the top and the plane stalls.

### Stall
Stall only triggers after a sustained period (~2.5 s) of **both**:
1. Nose more than ~15° above the horizon
2. Airspeed near zero

When stalling:
- All pitch control is lost
- The nose drops automatically toward the velocity vector (natural stall fall)
- After falling **¼ of the screen height**, pitch control returns — press either pitch key to pull out

**Touching the ceiling triggers an immediate stall regardless of speed.**

A flashing **STALL!** label appears on the plane. When recovery is available it changes to **PULL OUT!**

### Airspeed indicator
A small bar floats below each airborne plane:
- Green → healthy cruise speed  
- Orange → low speed, approaching danger  
- Red → near/at stall speed  
- Red tick mark → stall speed threshold

### Crash & respawn
A crash (high-speed ground impact) lowers the flag by ~35 %. If the flag is not yet at zero the plane respawns at its hangar after ~1.5 s with the engine off. A soft landing (low speed touchdown) is safe and the plane sits on the runway until the player restarts the engine.

---

## Code structure

Everything lives in a single `index.html` `<script>` block.

| Section | What it does |
|---|---|
| **AUDIO** | Web Audio API engine hum, gun, hit, explosion sounds |
| **CONSTANTS** | Physics tuning values (`GRAVITY`, `THRUST`, `DRAG`, `STALL_SPEED`, etc.) |
| **STATE** | Game state machine: `menu → instructions → playing → gameover` |
| **INIT** | Star field and cloud generation |
| **makePlayer** | Constructs a player object with all physics & state fields |
| **DRAWING** | `drawSky`, `drawGround`, `drawBase`, `drawFlag`, `drawPlane`, `drawBullet`, `drawPigeon`, `drawParticle`, `drawSpeedIndicator`, `drawHUD` |
| **updatePlayer** | Full flight model: ground taxi, stall, normal flight, ground collision, respawn |
| **spawnBullet** | Fires a bullet along the plane's heading |
| **updateBullets / updatePigeons / updateParticles** | Per-frame updates for projectiles, bonus birds, explosion particles |
| **checkGameOver** | Ends the round when ≤1 player is alive |
| **MAIN LOOP** | `loop()` calls `update()` then `draw()` via `requestAnimationFrame` |

### Key physics fields on each player object

| Field | Meaning |
|---|---|
| `angle` | Absolute heading in degrees (0 = right, 90 = up, 180 = left) |
| `initialFacingRight` | Fixed initial direction; used for drawing orientation and auto-level target |
| `airspeed` | Forward component of velocity along current heading |
| `stallTimer` | Accumulates when nose-high + near-zero airspeed; stall triggers at 150 |
| `stalling` | True while in uncontrolled stall fall |
| `stallRecoverable` | True after falling H/4 — player can pull out |
| `respawning` | True during the hangar countdown after a crash |
| `flagY` | 0 = flag at top (full health), 1 = flag at ground (eliminated) |

### Restore point
A stable working state is tagged in git:
```
git log --oneline
```
To revert to the pre-flight-model-rewrite state:
```
git checkout <commit-hash> -- index.html
```
