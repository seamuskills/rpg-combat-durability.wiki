#Weapons are part of the weapon class so they have 8 attributes
### ap
ap is the armor-piercing value for the weapon, it is misnamed in the code as "hitchance".

more about ap and ac can be found [here](https://github.com/seamuskills/rpg-combat-durability/wiki/Armor-Class-(AC)-and-Armor-piercing-(AP))
### mindamage/maxdamage
These values are the minimum and maximum damage a weapon can do.

Each time you attack with a weapon it chooses a random number in a range using mindamage as the first number and maxdamage as the second.
### name
the display name of the weapon.
### attackone/attacktwo/attackthree
these values are the flavor text of the weapon

these string get printed when attacking with the weapon
### durability
The number of times a weapon can be used until it breaks. 