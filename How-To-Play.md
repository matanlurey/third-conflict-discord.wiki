Third Conflict is a turn-based strategy game with some elements of 4X titles.

* [How To Win](#how-to-win)
* [Units](#units)
  * [WarShips](#warships)
  * [StealthShips](#stealthships)
  * [Transports](#transports)
  * [Missiles](#missiles)
  * [Troops](#troops)
  * [System Defenses](#system-defenses)
  * [Factories](#factories)
  * [Planets](#planets)
# [Playing The Game](#playing-the-game)
  * [Attack](#attack-target)
  * [Build](#build-source-unit)
  * [End](#end)
  * [Move](#move-target)
  * [Recall](#recall-number)
  * [Scan](#scan-target)
  * [Scout](#scout-target)
  * [Summary](#summary)
  * [Troops](#troops)

## How To Win

You have two goals:

* Be the player with highest score by the last turn of the game.
* Be the last player standing by eliminating all of your opponents.

Generally speaking, you want to be scouting and attacking enemy systems, and building up and defending your systems. 

## Units

### WarShips

Large vessels designed for combat.

They destroy one enemy WarShip or Transport per round, and it takes two WarShips to attack an enemy StealthShip. WarShips can also bombard enemy planets from orbit. WarShips cost 1 point each to build.

### StealthShips

Medium-sized starships equipped with advanced electronics.

They are difficult to detect and target, and StealthShips always fire first when attacking. StealthShips are also preferred as Scouts, and cost 3 points each to build.

### Transports

Large, unarmed ships used to ferry troops and cargo.

Each Transport can carry 50 Troops or Build Points, and cost 3 points each to build.

### Missiles

High-speed, unmanned, expandable vehicles.

Missiles travel at twice the speed of regular fleets and are destroyed when they attack. Missiles attack, in order: System Defenses, StealthShips, Warships, Transports. If no mobile units are in the targeted system then 5 missiles destroy a factory. Missiles can also play a defensive role in combat.

### Troops

Equally efficient at defending and attacking, you'll need troops to garrison (and defend) your planets, as well as attack and invade enemy systems and planets. Unlike ships, you cannot build them - they are recruited per turn (per occupied planet) at friendly systems.

### System Defenses

Stationary organizations that defend star systems against attack.

Computers, detectors, planet-based short-range missiles, patrol boats, and energy weapons in fixed orbits. Defenses become more deadly in large numbers - 200 or more can be formidable. Up to 50 defenses can be built for every planet you control in a system. You need at least 25 defenses to detect enemy fleets.

### Factories

Orbital facilities that construct mobile military units.

You may have up to 50 factories in a single star system. Factories can also produce more factories - but this takes 3 turns. Other than factories in your "home" system, each factory can produce between 1 and 3 units each turn.

Each turn, one point is generated for each factory, and the system's current morale is then added, and the total is the number of build points available that turn for construction in that system.

If you have leftover points after new units are built, they are saved for next turn's production phase.

### Planets

## Playing The Game

You start the game with a single system. Use `!summary` to get an overview of the map and game.

### `attack <target>`

Attack an enemy system, for example `attack Bravo` or `attack B`.

By default, it tries to pick the closest system to attack _from_.
You can specify a system manually, e.g. `attack B --source A`.

You can send:

* WarShips: `--warships NUMBER`
* StealthShips: `--stealth NUMBER`
* Transports: `--transports NUMBER`
* Troops: `--troops NUMBER`
* Missiles: `--missiles NUMBER`
* Build Points: `--points NUMBER`

### `build <source> <unit>`

Changes the build queue for a system.

```
build Bravo warships
```

You can also build `transports`, `factories`, `planets`, `defenses`, `stealthships`, `missiles`, or `nothing`.

### `end`

Ends your turn. You can continue to play the game!

### `move <target>`

Similar to [attack](#attack-target), but to a friendly system:

```
move Bravo --source Alfa --warships 50
```

### `recall <number>`

Recalls a fleet or scout back.

```
recall 1
```

Or for a scout:

```
recall 1 --scout
```

### `scan <target>`

Scans a target system (friendly or enemy) for details.

### `scout <target>`

Sends a scout to target system. Similar to [attack](#attack-target), you may change the source system:

```
scout Bravo --source Alfa
```

### `summary`

Sends a summary of the current game.

### `troops`

You can invade (`troops invade`), unload (`troops unload`) or load (`troops load`).

For example:

```
troops invade Alfa
```

By default, it will auto-select all planets and all available troops. You can also specify:

```
troops unload Alfa --planet 2 --troops 25
``

## Advanced Tips

TBD.