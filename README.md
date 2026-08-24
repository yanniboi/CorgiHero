# CorgiHero

The purpose of this project is to document an integration between:

 - Hero Editor (2 directional and/or 4 directional) - https://assetstore.unity.com/packages/2d/characters/fantasy-heroes-character-editor-90592
 - Corgi Engine (and/or Topdown Engine) - https://assetstore.unity.com/packages/templates/systems/corgi-engine-2d-2-5d-platformer-26617

## [Roadmap](https://github.com/yanniboi/CorgiHero/issues/4)

Take a look at the roadmap to see where we are heading and how far we have gotten.

https://github.com/yanniboi/CorgiHero/issues/4


## Asset Documentation

### Corgi Engine:
 - https://corgi-engine-docs.moremountains.com/

### TopDown Engine
 - https://topdown-engine-docs.moremountains.com/index.html

### Hero Editor
 - https://github.com/hippogamesunity/HeroEditorHub/wiki/FAQ-&-Troubleshooting

### Hero Editor 4D
 - https://github.com/hippogamesunity/HeroEditor4DHub/wiki/FAQ-&-Troubleshooting


## Animation Parameters

### Both Engines (common)
 - `Activating` - type: Bool
 - `Alive` - type: Bool
 - `Crawling` - type: Bool
 - `Crouching` - type: Bool
 - `Damage` - type: Trigger
 - `Dashing` - type: Bool
 - `Death` - type: Trigger
 - `Grounded` - type: Bool
 - `Idle` - type: Bool
 - `Jumping` - type: Bool
 - `HitTheGround` - type: Bool
 - `Random` - type: Float
 - `RandomConstant` - type: Int
 - `Running` - type: Bool
 - `Speed` - type: Float
 - `xSpeed` - type: Float
 - `ySpeed` - type: Float
 - `Walking` - type: Bool

### Corgi Engine only
 - `Airborne` - type: Bool
 - `CollidingAbove` - type: Bool
 - `CollidingBelow` - type: Bool
 - `CollidingLeft` - type: Bool
 - `CollidingRight` - type: Bool
 - `Dangling` - type: Bool
 - `Diving` - type: Bool
 - `FacingRight` - type: Bool
 - `FallDamage` - type: Bool
 - `Flying` - type: Bool
 - `FlySpeed` - type: Float
 - `Gliding` - type: Bool
 - `Gripping` - type: Bool
 - `Jetpacking` - type: Bool
 - `DoubleJumping` - type: Bool
 - `LadderClimbing` - type: Bool
 - `LadderClimbingSpeedX` - type: Float
 - `LadderClimbingSpeedY` - type: Float
 - `LedgeHanging` - type: Bool
 - `LedgeClimbing` - type: Bool
 - `LookingUp` - type: Bool
 - `Pulling` - type: Bool
 - `Pushing` - type: Bool
 - `Swimming` - type: Bool
 - `SwimmingIdle` - type: Bool
 - `WallClinging` - type: Bool
 - `WallJumping` - type: Bool
 - `WorldXSpeed` - type: Float
 - `WorldYSpeed` - type: Float

### TopDown Engine only
 - `DashingDirectionX` - type: Float
 - `DashingDirectionY` - type: Float
 - `DashingDirectionZ` - type: Float
 - `DashStarted` - type: Bool
 - `Direction` - type: Float
 - `FallingDownHole` - type: Bool
 - `HorizontalDirection` - type: Float
 - `RelativeForwardSpeed` - type: Float
 - `RelativeLateralSpeed` - type: Float
 - `RelativeForwardSpeedNormalized` - type: Float
 - `RelativeLateralSpeedNormalized` - type: Float
 - `RemappedForwardSpeedNormalized` - type: Float
 - `RemappedLateralSpeedNormalized` - type: Float
 - `RemappedSpeedNormalized` - type: Float
 - `VerticalDirection` - type: Float
 - `WeaponEquipped` - type: Bool
 - `WeaponEquippedID` - type: Int
 - `YRotationSpeed` - type: Float
 - `zSpeed` - type: Float

### Contact
For more information join the Hero Editor discord (https://discord.com/invite/4ht2AhW) and join channel `#corgi-integration`
