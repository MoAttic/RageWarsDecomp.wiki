<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Source--Ai--player) | [Up](Home) | [Next](Source--Ai--playerai)

# player_updateplayercamera

Source: `Include/Ai/player_updateplayercamera.h`, `Source/Ai/player_updateplayercamera.c`

## Data

### struct Desc

```c
struct Desc
```

No docblock yet.

### struct ViewTuning

```c
struct ViewTuning
```

No docblock yet.

### struct SurfaceView

```c
struct SurfaceView
```

No docblock yet.

## Functions

### hudRules

```c
static inline CGameStatus *hudRules(void);
```

No docblock yet.

### Player_DrawHeadsUpDisplay

```c
void Player_DrawHeadsUpDisplay(Shared_HudPlayer *player, Shared_HudView *view);
```

No docblock yet.

### Player_UpdatePlayerCamera

```c
void Player_UpdatePlayerCamera(PlayerWeaponsUpdatePlayerCamera *player, BodyWeaponsUpdatePlayerCamera *body);
```

No docblock yet.

### Player_UpdateHealthRegeneration

```c
void Player_UpdateHealthRegeneration(SharedPlayer *player);
```

No docblock yet.

### Player_UpdateBodyMovementAndActions

```c
void Player_UpdateBodyMovementAndActions(SharedPlayer *player);
```

No docblock yet.

### Player_SetPlayerState

```c
s32 Player_SetPlayerState(SharedPlayer *player, void *stateContext, s32 state);
```

No docblock yet.

### Player_UpdateMovementSpeedFactor

```c
void Player_UpdateMovementSpeedFactor(void *actorView, void *bodyActor, PlayerGroundContactView *ground);
```

No docblock yet.

### Player_HasAmmoForMode

```c
s32 Player_HasAmmoForMode(void *object, s32 weaponNumber);
```

No docblock yet.

### Player_AddAmmo

```c
s32 Player_AddAmmo(void *player, s32 slot, s32 amount);
```

No docblock yet.

### Player_IsAmmoPickupBelowCapacity

```c
s32 Player_IsAmmoPickupBelowCapacity(void *context, s32 pickupType);
```

No docblock yet.

### Player_TryEnterHitReactionState

```c
s32 Player_TryEnterHitReactionState(void *player, void *bodyActor);
```

No docblock yet.

### Player_TryThrowSelectedActor

```c
s32 Player_TryThrowSelectedActor(void *playerObject, void *positionObject, s32 *stateFlags);
```

No docblock yet.

### Player_UpdateViewAngles

```c
void Player_UpdateViewAngles(Player *player, Player *body, ViewTuning *tuning);
```

No docblock yet.

### Player_UpdateGroundThrustAndBoost

```c
void Player_UpdateGroundThrustAndBoost(SharedPlayer *player, PlayerBodyPositionYawView *body, SharedMovement *movementProfile);
```

No docblock yet.

### Player_UpdateFlyingThrustAndBoost

```c
void Player_UpdateFlyingThrustAndBoost(SharedPlayer *player, PlayerBodyMotionView *body, SharedMovement *movementProfile);
```

No docblock yet.

### Player_UpdateWeaponSwayAndBob

```c
void Player_UpdateWeaponSwayAndBob(SharedPlayer *player, LevelActor *camera);
```

No docblock yet.

### Player_EaseOwnerHeightEffect

```c
void Player_EaseOwnerHeightEffect(struct EffectOwnerObject *object);
```

No docblock yet.

---

## Related

- Uses: [player_updatefragtagselection_data_player_updatefragtagselection_data](Include--Ai--Player--player_updatefragtagselection_data_player_updatefragtagselection_data), [Include/Ai/Weapon/weapon](Include--Ai--Weapon--weapon), [playerai_updatedelayeddamage__player](Include--Ai--playerai_updatedelayeddamage__player), [shared_pickupgoalnode](Include--Ai--shared_pickupgoalnode), [game_session](Include--Common--game_session), [player_action_and_pose_views](Include--Common--player_action_and_pose_views), [player_sequence_state](Include--Common--player_sequence_state), [small_records](Include--Common--small_records), [types](Include--types), [cteamselect](Source--Ai--cteamselect), [PLTFMCOL](Source--Engine--Unicol--PLTFMCOL), [gregion](Source--Engine--gregion)
- Used By: [Source/Ai/player](Source--Ai--player), [Source/Menu/pak](Source--Menu--pak)
- Related Blobs: none
