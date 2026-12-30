# ClueCrafters: Decoding Secrets in the Haunted Manor

A solo third-person **horror survival & strategy game** built in **Unreal Engine 5.2** as my B.Sc. final year project (Department of Multimedia & Creative Technology, Daffodil International University — defended February 17, 2024).

## Quick Specs
| Field | Details |
| :--- | :--- |
| **Role** | Solo Game Designer, Level Designer & Developer |
| **Engine** | Unreal Engine 5.2 (Blueprints, Lumen, Nanite) |
| **3D & Assets** | 3ds Max 2023, MetaHuman Creator, Quixel Bridge |
| **Audio** | MetaSounds |
| **Genre** | Survival Horror / Strategic Exploration |
| **Status** | Demo / v1.0 |

## Media & Documentation
- **[Gameplay / Final Defense Video (Google Drive)](https://drive.google.com/file/d/1pCbluIKiFwE3SlF-d00NCwkjjBE0fUhg/view?usp=drivesdk)**
- **[Full Final Year Project Report — PDF (Google Drive)](https://drive.google.com/file/d/1E0Qc6wrOLRm8yDzW6CWB9-pEYQ-awUGo/view?usp=drivesdk)**

## Premise
Set in a post-apocalyptic, pandemic-ravaged version of modern-day Bangladesh, the player explores an overgrown abandoned manor and campus. Armed only with a flashlight and limited supplies, you uncover hidden clues, solve environmental puzzles, and evade supernatural entities roaming the corridors.

## Key Systems & Mechanics
- **Character & IK System:** Custom MetaHuman protagonist retargeted to Unreal's third-person Blueprint character using chain mapping, with Foot IK for uneven terrain and Hand/Torso IK for wall climbing. Includes walking, sprinting, jumping, climbing, crouching/hiding, flashlight, shooting, and ragdoll physics.
- **Enhanced Input System:** Mapped actions via `Input Action` assets and `IMC Default`.
- **AI & Stealth:** Behavior Trees paired with Unreal's AI Perception component (sight and sound) driving enemy states — *idle, patrolling, searching, chasing, and attacking* — alongside stealth and distraction tactics.
- **Atmosphere & Lighting:** Dynamic Lumen global illumination contrasting moonlit exteriors with flickering dark interiors, atmospheric fog, and post-processing color grading.
- **Audio & UI:** MetaSound Sources with distance attenuation for tension cues, paired with minimalist dark menu and HUD design inspired by *Assassin's Creed* and *Ashen*.

## Development Workflow
- **Pre-Production:** Concept, storyboarding, mind mapping, Gantt scheduling, MetaHuman creation, base level blockout, and prop selection.
- **Production:** Blueprint event graphs, IK retargeting, Behavior Trees, environment detailing, lighting, UI/menus, input mapping, and MetaSounds.
- **Post-Production:** Post-processing/color correction, bug fixing (movement, climbing, combat, health/stamina), and optimization.

## Inspirations & References
*The Last of Us* · *Metro Exodus* · *Silent Hill* · *S.T.A.L.K.E.R.* · *Assassin's Creed* · *Ashen*

## License & Notes
Large Unreal Engine project binaries (`.uasset` / builds) and raw video files are hosted externally on Google Drive rather than Git LFS to keep this showcase lightweight.
