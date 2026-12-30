# Champion Abilities Prototype (Unreal Engine, Blueprints)

A top-down champion prototype built in Unreal Engine, inspired by League of Legends. It has three abilities (a skillshot, a dash, and an area attack), mana and cooldowns, a HUD, and hit feedback. The ability numbers live in a **Data Table**, so they can be tuned without opening a Blueprint.

> Unofficial fan project for learning. Not affiliated with or endorsed by Riot Games.

**Demo video:** [(https://youtu.be/pyE1y1eBx5k)]

![Gameplay overview](docs/images/overview.gif)

## Abilities

| Key | Ability | What it does | How it works |
|-----|---------|--------------|--------------|
| Q | Skillshot | Fires a projectile toward the cursor that damages the first enemy it touches | Spawns a projectile Blueprint with a Projectile Movement component. Uses overlap events (not physics collision) and Unreal's built-in damage system |
| E | Dash | Launches the champion toward the cursor | Launch Character with a flattened aim direction. Speed comes from the Data Table |
| W | Area attack | Instantly damages every enemy in a circle at the cursor | Sphere Overlap query, then a loop that applies damage to each enemy found. A ground indicator is sized from the Data Table radius |

![Q skillshot](docs/images/q-skillshot.gif)
![E dash](docs/images/e-dash.gif)
![W area attack](docs/images/w-area.gif)

## Systems

- **Data-driven abilities.** A struct (`S_AbilityData`) defines the columns and a Data Table (`DT_Abilities`) holds one row per ability: damage, projectile speed, lifespan, cooldown, mana cost, dash speed, and radius. Blueprints look up their row by name. Changing a value in the table changes the ability with no Blueprint edits.
- **Mana and cooldowns.** Every cast checks "off cooldown and enough mana," pays the cost, runs the ability, then starts the cooldown timer. Mana regenerates over time.
- **HUD.** A Widget Blueprint shows a mana bar and a dimming indicator for each ability while it is on cooldown.
- **Target dummy.** Takes damage through Unreal's `AnyDamage` event, shows a floating health bar, and resets when it reaches zero.
- **Hit feedback.** The target flashes red, the projectile spawns a Niagara particle burst on impact, and the camera shakes on dashes and hits. One shake asset is reused at different scales.

![HUD](docs/images/hud.png)
![Blueprint Example](docs/images/BlueprintExample.png)

## Running the project

**Requirements:** Unreal Engine [5.9.0], and [Git LFS](https://git-lfs.com) (Blueprint and map files are stored with LFS).

1. Install Git LFS, then run `git lfs install` once.
2. Clone this repository.
3. Right-click the `.uproject` file and choose **Generate project files** if prompted, then open it.
4. Press Play.

**Controls:** Click to move. **Q** skillshot. **E** dash. **W** area attack (all aimed at the mouse cursor).

## Project layout

- `Content/` holds the Blueprints, widgets, materials, effects, and the ability data table
- Key assets: `BP_TopDownController` (input and ability logic), `BP_QProjectile`, `BP_AoEIndicator`, `BP_TargetDummy`, `WBP_HUD`, `WBP_EnemyHealthBar`, `S_AbilityData`, `DT_Abilities`
