# Armor Class
Armor class is a decimal percentage value from 0 to 1.

Armor Class decides how much damage you (or the enemy) doesn't take from the attack.
# Armor Piercing
Armor-piercing is also a decimal percentage value from 0 to 1.

Armor-piercing is stored in the weapon rather than the Creature.
# Armor-piercing and armor class interacting
If the armor-piercing is greater than the armor class, the armor class absorbs half damage. (e.g. 0.5 ac vs a weapon of 0.75 ap will absorb 25% of damage)

If the armor-piercing is less than the armor class, the armor class absorbs full damage (e.g. 0.5 ac vs 0.25 ap will absorb 50% of all damage)
