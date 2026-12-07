# Final Project Reflection

**Name:** Caleb Miller
**Project title:** Animal Exchange
**Skills combined:** Animation + Creative Coding

---

## 1. What I Made

This Scratch project is a 2D animal-themed fighting game featuring three main fighters: **MuiTai Mouse**, **Samurai Squid**, and **Sneaky Snake**. Players select a character and battle an AI opponent across multiple arenas, using directional movement, jumping, blocking, and combo attacks—including light/heavy punches, kicks, and character-specific ranged specials like shurikens and poison spit. Combat mechanics track player and enemy health bars (`PHP`, `EHP`), stun states, knockback physics, invincibility frames (`IFRAME`), and collision detection. The game also incorporates custom sound effects, hit-flash visual feedback, animated background menus, and win/loss broadcast states that resolve each match.

---

## 2. Skill Integration

* **State Machine & Event-Driven Programming:** I managed complex character states (idle, moving, jumping, blocking, attacking, stunned) using variables and Scratch's broadcast messaging system (`Hit`, `Ouch`, `DMG`, `BLOCK`, `P1 Win!`) to coordinate interactions across sprites without collisions overlapping or breaking.
* **2D Game Physics & Math:** I implemented custom horizontal movement, gravity/jumping arcs, directional facing, and knockback trajectories using X/Y coordinate manipulation and velocity variables.
* **Combat & Game Balance Design:** I engineered mechanics like invincibility frames (`IFRAME`), hitboxes/collision detection, damage scaling, combo chaining, stun locks, and character-specific movesets (melee vs. ranged projectiles) to make fights feel responsive and fair.
* **Basic Enemy AI:** I programmed opponent behavior that tracks the player's position and responds dynamically with movement, attacks, and defensive actions.
* **UI & HUD Engineering:** I built interactive character and arena selection menus alongside real-time health bars (`PHP` and `EHP`) that update dynamically during gameplay.
* **Digital Art, Animation & Audio Design:** I created and arranged multi-frame sprite animations for different combat stances, visual hit-flash effects, stage backgrounds, and synchronized sound effects for impacts and actions.
---

## 3. Process

Building this fighting game in Scratch started with creating a solid core combat engine before expanding it into a full multi-character roster. Here is how the development process came together and the main technical hurdles I had to solve along the way:

### Building the Core Engine First

I began by designing a single fighter—starting with **MuiTai Mouse**—to establish the foundational movement and combat rules. Before worrying about multiple characters or arenas, I had to build a reliable state machine using variables and broadcast messages (`Hit`, `Ouch`, `DMG`, `BLOCK`) so a character couldn't jump, block, and throw a punch all at the same time. Once the gravity, knockback physics, and player/enemy health bars (`PHP` and `EHP`) felt responsive, I expanded the roster to include **Samurai Squid** and **Sneaky Snake**, giving each fighter unique melee combos and ranged specials like shurikens and poison spit.

### The Challenge of Copying Code Between Characters

Because Scratch doesn't support object-oriented classes or shared parent scripts across sprites, duplicating the combat logic from one character to another was one of the hardest parts of development:

* **Local vs. Global Variable Conflicts:** When dragging scripts from MuiTai Mouse onto Samurai Squid or Sneaky Snake, variables set to "For this sprite only" had to be carefully audited so one fighter's cooldowns, stun states, or invincibility frames (`IFRAME`) wouldn't accidentally overwrite the opponent's.
* **Customizing Timing and Hitboxes:** Even though the core movement was copied, every character had different sprite dimensions and attack animations. I had to manually re-tune frame delays, costume switches, and collision distances for each fighter so a fast melee strike felt distinct from a ranged projectile.
* **Duplicated Bug Fixes:** Whenever I discovered a flaw in the core combat loop—like a player getting stuck in a stun state—I couldn't just fix it in one place. I had to hunt down and patch the exact same block stack across every playable fighter and enemy AI script.

### Other Major Technical Hurdles

* **Preventing Multi-Hit Glitches:** Early on, a single punch or projectile would register damage on every frame it touched the opponent, draining an entire health bar in a split second. I solved this by engineering an `IFRAME` (invincibility frame) system and strict broadcast flags so each attack only dealt damage once.
* **Synchronizing Broadcasts and Animations:** Coordinating simultaneous actions—such as playing an impact sound, flashing the hit sprite, applying knockback, and deducting health—required strict timing so scripts wouldn't interrupt or cancel each other mid-animation.
* **Balancing Enemy AI:** Programming the opponent to track my position and react with blocks, jumps, and counterattacks took heavy trial and error to ensure the AI felt challenging without becoming unbeatable or getting stuck at the edges of the stage.
---

## 4. Meaning

This project represents more than just a playable game—it is proof that I can take a complex, creative idea from a blank screen to a finished, working system.

Turning Creativity into Logic: Coming up with characters like MuiTai Mouse, Samurai Squid, and Sneaky Snake was the fun part, but making them actually fight required translating imagination into strict rules, physics, and timing. It taught me how creative design and technical problem-solving depend on each other.

Resilience Through Debugging: Working around Scratch's limitations—like manually duplicating code across sprites and fixing multi-hit glitches—showed me how to stay patient when things break. Every bug I tracked down made me better at breaking big, overwhelming problems into smaller, solvable pieces.

A Foundation for Future Projects: Even though I built this in a block-based environment, the concepts I figured out—state machines, hitboxes, invincibility frames, and AI behavior—are the exact same building blocks used in professional game engines. For me, this game is a milestone that proves I have the persistence and instincts to build real software.

---

## 5. AI Use

No ai was used for the project creation but Google Gemini was used to help organize and reiterate my thoughts for the reflection.


---

> **Total target: ~500 words across sections 1–4.**
