# Enemy attributes
Because enemies use the Creature class, they have 6 attributes.
### hp/maxhp
hp is the value of health the enemy has left.

when this value goes below 1, the enemy dies, when the enemy dies their hp is set to their maxhp so that next time you fight them they will be at full hp.
### ac
ac is the armor class of the enemy.

You can find more about ac [Here](https://github.com/seamuskills/rpg-combat-durability/wiki/Armor-Class-(AC)-and-Armor-piercing-(AP)).
### weapon
This attribute is the enemy's weapon.

More on weapons [here](https://github.com/seamuskills/rpg-combat-durability/wiki/Weapons)
### name
Name is the enemy that is used during combat.
### coins
The coins attribute decides how many coins the player gets when the enemy dies.