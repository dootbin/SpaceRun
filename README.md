# SpaceRun

An iOS arcade-style space shooter game built with Swift and SpriteKit. Navigate your spaceship through asteroid fields, battle enemy ships, collect power-ups, and survive as long as possible.

## Features

- **Touch Controls**: Intuitive touch-based ship movement - your ship follows your finger
- **Automatic Firing**: Ship automatically fires photon torpedoes while in motion
- **Dynamic Obstacles**:
  - Asteroids of varying sizes
  - Enemy ships with curved flight paths
- **Power-up System**:
  - Weapons power-up (increased fire rate)
  - Health power-up (shield restoration)
- **Shield System**: Visual shield indicator with health bar
- **Particle Effects**:
  - Ship thrust particles
  - Explosion effects for ships and asteroids
- **HUD Display**:
  - Score counter
  - Elapsed time
  - Health bar
  - Power-up timer
- **Parallax Star Field**: Dynamic background with depth effect
- **Sound Effects**: Laser shots and explosions
- **Game Over & Replay**: Restart functionality after ship destruction

## Tech Stack

- **Language**: Swift 4+
- **Framework**: SpriteKit (Apple's 2D game framework)
- **Platform**: iOS
- **IDE**: Xcode
- **Architecture**: Scene-based game architecture

## Project Structure

```
SpaceRun/
├── SpaceRun/
│   ├── AppDelegate.swift              # iOS app lifecycle
│   ├── GameViewController.swift       # Main view controller
│   ├── GameScene.swift               # Core game logic and scene management
│   ├── HUDNode.swift                 # Heads-up display (score, time, health)
│   ├── StarField.swift               # Parallax background star effect
│   ├── SKEmitterNodeExtention.swift  # Particle emitter extensions
│   └── SKSpriteNodeExtention.swift   # Sprite node extensions
├── SpaceRun.xcodeproj/               # Xcode project file
├── Assets.xcassets/                  # Image assets
└── shield.sks                        # Shield particle effect
```

## Game Components

### GameScene.swift
The main game scene containing:
- Ship movement and control logic
- Collision detection system
- Obstacle spawning (asteroids, enemies, power-ups)
- Score management
- Game state handling (play, game over, restart)

### HUDNode.swift
Heads-up display system featuring:
- Score display with animations
- Game timer
- Health bar with visual feedback
- Power-up duration indicator

### StarField.swift
Background parallax effect:
- Random star generation
- Variable star speeds for depth illusion
- Memory-efficient star lifecycle management

## Prerequisites

- macOS with Xcode 10+
- iOS 11.0+ deployment target
- Swift 4+

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/SpaceRun.git
   cd SpaceRun
   ```

2. Open the project in Xcode:
   ```bash
   open SpaceRun.xcodeproj
   ```

3. Select your target device or simulator

4. Build and run (Cmd + R)

## How to Play

1. **Movement**: Touch and hold anywhere on the screen. Your ship will follow your finger.

2. **Shooting**: Weapons fire automatically while your finger is on the screen.

3. **Avoid Obstacles**:
   - Gray asteroids spin and fall from above
   - Enemy ships follow curved flight paths

4. **Collect Power-ups**:
   - **Blue orbs**: Increase firing rate temporarily
   - **Health packs**: Restore shield health

5. **Survive**: Stay alive as long as possible and achieve the highest score!

## Scoring

| Action | Points |
|--------|--------|
| Destroy asteroid | 100 |
| Collect health (shield active) | 500 |
| Collect health (shield inactive) | 1000 |

## Game Mechanics

### Ship Health System
- Starting health: 2 hit points
- Shield activates at 3+ health
- Visual indicators change color based on health level
- Ship explodes at 0 health

### Power-up Duration
- Weapons power-up: 5 seconds of rapid fire
- Fire rate increases from 0.5s to 0.1s between shots

### Obstacle Spawn Rates
- Asteroids: ~70% chance per spawn
- Enemy ships: ~20% chance
- Weapons power-up: ~7% chance
- Health power-up: ~3% chance

## Assets Required

The game expects the following image assets:
- `Spaceship.png` - Player ship sprite
- `photon` - Torpedo projectile
- `asteroid` - Asteroid obstacle
- `enemy` - Enemy ship sprite
- `powerup` - Weapons power-up
- `healthPower` - Health power-up
- `shootingstar` - Star field particles

Particle effect files (.sks):
- `thrust.sks` - Ship engine effect
- `shipExplode.sks` - Ship explosion
- `obstacleExplode.sks` - Obstacle explosion
- `shield.sks` - Shield effect

Sound files:
- `laserShot.wav` - Torpedo firing
- `explosion.wav` - Ship explosion
- `darkExplosion.wav` - Asteroid/enemy explosion

## License

This project is available for educational purposes.
