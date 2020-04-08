## Starcaft 2 Automatic Targeting
source (https://liquipedia.net/starcraft2/Automatic_Targeting)

Automatic Targeting is the part of the Tactical AI that chooses the targets for regular attacks when there are targets in range but the player has not explicitly specified a target.
It governs the target choice for the weapons of all units and buildings carrying out one of these commands:
* Stop (also known as "idling")
* Hold Position
* Patrol
* Attack-Move
* Follow Ally

<!-- [extra new-line to compensate for poor css] -->

It does not concern units carrying out one of these commands:
* Move
* Attack Target
* Any spell or ability

<!-- [extra new-line to compensate for poor css] -->

Once a target is chosen, it will remain the target until it ceases being a valid target (e.g., dies, becomes invisible, or goes up a ramp), leaves the weapon range or a higher-priority target enters the weapon range.

## Priority Criteria
A unit (or building) considers all valid targets within the '''Scan Range''' of its weapons. The default Scan Range of most units is 5 or Weapon Range, whichever is greater. In Legacy of the Void, the minimum scan range of most ground units was changed to Weapon Range + 0.5 (remaining at 5 for low-range units), except for the Thor's High-Impact Payload Anti-Air weapon, static defence buildings, and the Siege Tank's Siege Mode weapon.

The criteria for target selection are, from most to least important:
* Which targets are threats to me?
* Which targets have the highest Attack Target Priority (ATP) values?
* Which targets allow me to use my primary weapon?
* Only if I lost my previous target: Which target is the closest?

<!-- [extra new-line to compensate for poor css] -->

The four following sections elaborate on each of the criteria.
The later criteria are only taken into account if there are multiple equally good targets for each of the previous criteria.

... for more see here: https://liquipedia.net/starcraft2/Automatic_Targeting