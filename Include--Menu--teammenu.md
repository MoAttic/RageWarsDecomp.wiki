<!-- cakeunbake:generated, do not edit by hand -->

[Prev](Include--Menu--smp_records) | [Up](Home) | [Next](Include--Menu--track_tables)

# teammenu

Source: `Include/Menu/teammenu.h`

## Data

### struct CBarrelWeapon_t

```c
struct CBarrelWeapon_t (typedef CBarrelWeapon)
```

The weapon barrel (wheel) menu: CBarrel_t and CBarrelWeapon_t of the debug catalog.

Behavior:

- Describes one weapon on the wheel, its enabled state and its rotation, spin and scale, which the wheel animates and draws.

### struct CBarrel_t

```c
struct CBarrel_t (typedef CBarrel)
```

The weapon wheel with its mode, timers, rotation, glow, 36 weapon slots and selection state.

Behavior:

- Runs the weapon selection wheel a player opens in play, which tracks the opening, the highlighted weapon and the quick select.

### struct TeamMenuSlot

```c
struct TeamMenuSlot
```

One slot of the team wheel: its team, enabled state, angle, angular velocity and scale.

Behavior:

- A disabled slot MUST NOT be chosen.

### struct TeamMenu

```c
struct TeamMenu
```

The team wheel menu: its phase, opening amount, spin, four slots, cursor and hover.

Behavior:

- A player MUST pick an enabled slot before the wheel closes.

### struct Item

```c
struct Item
```

One drawn item of the team wheel with its slot, weapon, position, icon and size.

Behavior:

- Places one weapon icon on the wheel.

### struct Entry

```c
struct Entry
```

The wheel seen from one slot: offsetting the menu by a slot stride lands its team and enabled words.

Behavior:

- Lookups MUST step by the size of one slot.

### struct TeamMenuIcon

```c
struct TeamMenuIcon
```

One icon of the team wheel with its slot, position, icon and size.

Behavior:

- Places one team icon on the wheel.

### struct MenuCteamselectDrawTeamWheel

```c
struct MenuCteamselectDrawTeamWheel
```

The wheel as drawing reads it.

Behavior:

- Drawing MUST show the wheel only while it is active.

## Functions

None.

---

## Related

- Uses: [animation](Include--Common--animation), [numberpadscreen](Include--Common--numberpadscreen), [runtime_declarations](Include--Common--runtime_declarations), [sharedplayer](Include--Common--sharedplayer), [track_spline](Include--Common--track_spline), [vector4f](Include--Common--vector4f), [scroll](Include--Menu--scroll), [types](Include--types)
- Used By: [aiprofile](Include--Common--aiprofile), [cbarrel](Source--Ai--cbarrel), [cteamselect](Source--Ai--cteamselect), [sequence](Source--Engine--Cinema--sequence), [Source/Menu/Items/character](Source--Menu--Items--character), [playerstate](Source--Menu--Misc--playerstate), [status](Source--Menu--Pak--status), [extraoptions](Source--Menu--extraoptions), [track](Source--Menu--track), [track_angles](Source--Menu--track_angles), [smp_list](Source--Ui--Tsmos--Smp--smp_list), [initfrontendmenus](Source--Ui--Tsmos--initfrontendmenus), [tsmos_initializeeuropeanfrontend](Source--Ui--Tsmos--tsmos_initializeeuropeanfrontend), [smp](Source--Ui--smp), [extra_options_menu](Source--extra_options_menu)
- Related Blobs: none
