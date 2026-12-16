# Skate Mod (Fabric, Minecraft 26.1.2)

## Setup
1. Use Java 25 and Gradle 9.4.1 or newer.
2. Regenerate the 34 deck skins with `powershell -ExecutionPolicy Bypass -File tools/generate_skate_assets.ps1`; it preserves the supplied skateboard item icon. Regenerate the clean ramp models and ramp texture with `powershell -ExecutionPolicy Bypass -File tools/generate_ramps.ps1`.
3. Build: `gradle build`, then take the jar from `build/libs/`.
4. Install the jar alongside Fabric API and Mod Menu.

## Items
- Skateboard: right-click a block to place a board on a nearby clear top surface; each newly placed board gets a random skin. Right-click the board to ride.
- Small Wooden Ramp / Big Wooden Ramp: the slope rises in the direction you were facing when you placed it.

## Controls
| Key | Action |
|-----|--------|
| G | Open skin selector (34 skins) |
| W / S | Push / brake (S while moving forward) |
| A / D | Steer on the ground, spin in the air |
| Space | Ollie on the ground; ride up a ramp to launch off the top |
| Z | Kickflip once per press while airborne |
| X | Heelflip once per press while airborne |
| C | Frontflip once per press while airborne |
| V | Backflip once per press while airborne |
| B | Pop Shove-it once per press while airborne |

All movement keys follow the Minecraft controls in Options → Controls, so remapped keyboard layouts work too. The board coasts to a stop after you release movement. Press Z+B for a 360 flip or X+B for a varial heelflip. Use Random skin in the skin selector for random deck designs, or click a design to choose it. The rider leans, tucks, and somersaults with the board in third person. Ollies clear one-block obstacles at all height settings; board and rider collision checks include flowers and crops, and the deck tilts as it follows ramps and steps. Landing a trick shows its score in the action bar. Spins are named by total rotation (180, 360, 540, 720, 900). Settings are under Mod Menu → Skate Mod and are saved to `config/skatemod.json`.

