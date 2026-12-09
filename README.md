# GlitchHoppers

A 2D action-platformer game with dual-world mechanics (Normal/Glitch worlds), featuring top-down exploration and side-scrolling combat phases.

## 🎮 Game Overview

GlitchHoppers combines two distinct gameplay styles:
- **Top-Down Exploration** - Navigate an overworld, transform between human/boat forms, collect coins, and select levels
- **Side-Scrolling Platformer** - Battle enemies, defeat bosses, and master the dual-world switching mechanic

## 🏗️ Project Structure

```
Assets/
├── TopDown/                    # Top-down exploration mode
│   ├── GameManager.cs          # Singleton for persisting minimap position between scenes
│   ├── Pausilicious.cs         # Pause menu with resume, main menu, exit, mute
│   ├── MiniMapPlayerSpawner.cs # Spawns player at saved minimap position
│   ├── character/
│   │   ├── TransformManager.cs # Human ↔ Boat transformation (press O)
│   │   ├── protag - human form/
│   │   │   ├── TopDown.cs      # 8-directional movement + animations
│   │   │   └── CameraFollower.cs
│   │   └── protag - boat form/
│   │       ├── BoatController.cs  # Boat movement (5 directions)
│   │       └── DirectionalColliders5.cs # Direction-based collision
│   ├── ui/
│   │   ├── Minimap/            # Minimap with player dot tracking
│   │   ├── LevelSelectorUI.cs  # Level selection with info popups
│   │   ├── SceneButton.cs      # Clickable level buttons on minimap
│   │   ├── CoinHunt/           # Collectible coin system
│   │   └── cutscene/           # Narrated cutscenes with subtitles
│   └── background/             # Parallax backgrounds & world switching
│
├── Platformer/                 # Side-scrolling combat mode
│   ├── Character/
│   │   ├── Movement/PlayerController.cs  # Movement, crouch, jump, attacks
│   │   ├── Healthbar/PlayerHealth.cs     # Health system with UI
│   │   ├── Healthbar/CooldownBar.cs      # Heavy attack cooldown UI
│   │   ├── Attack/SlashHitbox.cs         # Melee hitbox activation
│   │   ├── Death.cs                      # Fall death detection
│   │   └── BossBattleHitbox.cs           # Boss-specific hitbox
│   ├── Enemy/
│   │   ├── EnemyHealth.cs      # Heart-based health UI for enemies
│   │   ├── IDamageable.cs      # Damage interface
│   │   ├── Gollum/BadgerAI.cs  # Patrol/charge melee enemy
│   │   ├── LeafArcher/         # Ranged + melee archer enemy
│   │   │   ├── ArcherAI.cs
│   │   │   ├── MeleeHitbox.cs
│   │   │   └── Arrow.cs
│   │   └── EvilWizard/         # Teleporting wizard enemy
│   │       ├── WizardAI.cs
│   │       └── WizardAttackTrigger.cs
│   ├── Boss/
│   │   ├── MartialHero/        # Multi-phase boss fight
│   │   │   ├── BossController.cs
│   │   │   ├── BossPhaseManager.cs
│   │   │   ├── fluidMove.cs
│   │   │   └── [hitboxes]
│   │   ├── Background/         # Infinite parallax + tilemap replication
│   │   └── UI/                 # Boss health bar, screen shake, flash
│   ├── background/
│   │   ├── ParallaxBg/         # Multi-layer parallax (ParallaxLayer.cs)
│   │   ├── WorldSwitch.cs      # Tab to toggle Normal/Glitch worlds
│   │   ├── NewTileSwitcher.cs  # World switching with spikes/platforms
│   │   ├── MovingTiles.cs
│   │   └── Portal/             # Scene transitions with screen flash
│   ├── UI/
│   │   ├── PauseMenu.cs        # Pause with restart option
│   │   ├── UIButtonScaler.cs   # Hover scale animation
│   │   ├── CameraShake.cs
│   │   └── intropotrait/       # Dialog system with typewriter effect
│   └── Enemy/Projectile/Trap/  # Environmental hazards
│
└── Scenes/                     # Unity scenes
    ├── MainMenu.unity
    ├── Glitch.unity            # Top-down hub
    ├── Level2-8.unity          # Platformer levels
    ├── BossFight.unity
    ├── Cutscene.unity
    └── Intro.unity
```

## ⚙️ Key Systems

### Dual World Switching
Press **Tab** to toggle between Normal and Glitch worlds:
- Different tilemaps, spikes, moving platforms per world
- Screen flash + camera shake on switch
- Persists across scenes via `NewTileSwitcher.Instance`

### Character Forms (Top-Down)
- **Human**: 8-directional movement, walk/run animations, idle variations
- **Boat**: 5-directional movement, directional colliders
- Switch with **O** key via `TransformManager`

### Combat System (Platformer)
- **Normal Slash** (Space): Quick attack, 1s cooldown
- **Heavy Slash** (Shift+Space): High damage, 3s cooldown, cooldown bar UI
- **Crouch** (S/Down): Reduces collider, half speed
- **Jump** (W/Up): Standard platformer jump

### Enemy Types
| Enemy | Behavior |
|-------|----------|
| Badger | Patrols, charges when in range |
| Leaf Archer | Shoots arrows at distance, melee up close |
| Evil Wizard | Teleports after hits, teleports player after 3 hits |

### Boss: Martial Hero
Multi-phase boss with:
- Phase management via `BossPhaseManager`
- Fluid movement patterns
- Whirlwind, fire bomb, and melee attacks
- Screen shake, flash, and health bar UI

## 🎨 Art & Animation
- Sprite-based 2D animations (walk, run, idle, attack, hurt, die)
- Directional sprites with automatic flipping
- Parallax backgrounds with infinite scrolling
- Particle effects for attacks and world switching

## 🔊 Audio
- Background music with mute toggle in pause menus
- Sound effects for attacks, damage, world switching
- Narrated cutscenes with subtitle timing

## 📦 Requirements
- Unity 2022.3+ (LTS)
- TextMeshPro package
- Input System package
- 2D Tilemap package

## 🚀 Getting Started
1. Open project in Unity Hub
2. Load `Assets/Scenes/Intro.unity` or `MainMenu.unity`
3. Press Play

## 🎯 Controls

### Top-Down Mode
| Key | Action |
|-----|--------|
| WASD / Arrows | Move |
| Shift | Run |
| O | Transform Human ↔ Boat |
| Escape | Pause |
| Mouse | Click level buttons |

### Platformer Mode
| Key | Action |
|-----|--------|
| A/D / ←/→ | Move |
| W / ↑ | Jump |
| S / ↓ | Crouch / Fast fall |
| Space | Normal Slash |
| Shift+Space | Heavy Slash |
| Tab | Switch World (Normal/Glitch) |
| Escape | Pause |

## 📸 Screenshots

### Top-Down Exploration
![TopDown Gameplay](Assets/TopDown/ui/Minimap/ShowCase.png)
*Minimap with level selection and player tracking*

### Platformer Combat
![Platformer Gameplay](Assets/Platformer/UI/intropotrait/ShowCase.png)
*Side-scrolling combat with dual-world mechanics*

### Boss Fight
![Boss Fight](Assets/Platformer/Boss/UI/ShowCase.png)
*Multi-phase boss battle with health bar*

### World Switching
![World Switch](Assets/Platformer/background/ParallaxBg/ShowCase.png)
*Normal ↔ Glitch world transition with parallax*

## 🛠️ Development Notes

### Code Cleanup Performed
- Removed empty template scripts (`NewMonoBehaviourScript.cs`)
- Consolidated duplicate world switchers (`Worldswitcherkimarandi` → `WorldSwitcher`)
- Consolidated duplicate parallax scripts (`Parallaxkimarandi` → `ParallaxLayer`)
- Removed old `TileMapSwitcher.cs` (replaced by `NewTileSwitcher.cs`)
- Fixed naming: `topdown.cs` → `BoatController.cs`, `AttckTrigger.cs` → `AttackTrigger.cs`
- Removed inappropriately named file in `UI/intropotrait/`

### Architecture Patterns
- **Singletons**: `GameManager`, `CoinManager`, `DialogManager`, `NewTileSwitcher`
- **Interfaces**: `IDamageable` for unified damage system
- **Component-based**: Separate scripts for movement, health, attacks, AI
- **Coroutine-driven**: Cutscenes, dialog typing, screen flashes, cooldowns

## 📄 License
See [LICENSE](LICENSE) file.

## 👥 Credits
Developed by the GlitchHoppers Team