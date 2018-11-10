## Commands

### Travel

* `n` `s` `e` `w` `ne` `nw` `se` `sw`: moves in specified direction.
* `move 23 27` moves to location X=23, Y=27, but it must be within one step's range.
* `travel n` moves to zone to the north, but only if current zone is conquered.
* `creep` reduces your step-size to 1, so going `n` will move you one square north only.
* `creep` again un-toggles the creeping so that one step equals your speed again.
* `citytravel` attempts to travel to that city from your current city for a fee.

### Information

* `score` shows hp, mp, stamina, buffs and debuffs, and other transient things.
* `stats` shows levels, experience, max hp and other scores, strength and other attributes.
* `abilities` shows abilities learned.
* `i` or `items` shows your money, loot, supplies/ammo, and equipment.

### Trade

* `buy greatsword5` attempts to buy a two-handed sword of quality 5. If your current equipment is worth money, it will be sold second-hand for some money.
* `buy shield0` attempts to buy a shield of quality 0. Quality 0 items are free.
* `buy mainhand sword2` attempts to buy a sword of quality 2 and equip to your main hand.
* `buy offhand sword2` attempts to do the same for the off hand.
* `sell` dumps all your loot and converts it to money.
* `deposit 5000` deposits 5000 units of money into the bank, `withdraw 5000` does the opposite.
* `repair` will repair all your equipment in exchange for money.