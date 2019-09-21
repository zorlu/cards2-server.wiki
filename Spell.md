# Spell

### Aura
Aura is a creature card spell that waits a specific global game event to trigger. For usage take a look at 
 `/admin/server/spell/?spell_type__exact=aura`

Example:
*Whenever you play a creature card, give it +1/+1*

* **Aura Give** is a spell bound to main Aura spell. Aura give holds hpdp +1 spell to target *aura:target*
* **Aura Take** NotImplemented, the idea was, whenever aura owner creature dies, give hpdp -1 to all effected *aura:target* cards so we take back whatever we give.

### Buff Add
Give spell to a creature card. That can be harmfull for applying to an enemy creature. Only one Buff allowed per creature.

Example:
*At the end of owner's turn, deal 1 damage to adjacent creatures.*

### Remove Buff
Remove any kind of buff applied to target.

### Damage
Reduces hp of the target. positive "amount" field is required.

Example:
*Deploy: Deal 1 damage*

### Dp
Increase/Decrease dp of the target. "dp" field is required. (negative value=decrease dp is not tested)

Example:
*Deploy: Give +2 Attack to a random friendly creature*

### Draw
Spell effect that whenever triggers a player draw card(s)

Examples:

* *Death: Draw two cards*
* *Whenever this creature takes damage, draw a card*

### Execute
Calls card.kill() method and sends it to the graveyard.

Examples:

* *Death: Execute the destroyer of this card* (target is destroyer)
* *Choose an enemy creature, execute it* (target is opponent:ground:selected)

### Hp
Increases hp of the target. a positive "hp" field is required.

Example: *Give +1 health to a random friendly creature*

### HpDp
Increases health and attack of the target. positive "hp" and positive "dp" fiels are required.

Examples:

* *Deploy: Give +1/+1 to a friendly creature*
* *Whenever this card reveives damage, give +1/+1 to adjacent creatures.*

### Restore
Restores a damaged creature's health. positive "amount" field is required.

Example: *Deploy: Restore 3 Health to a random damaged friendly creature*

### Return Hand
Return a creature card from ground to owner's hand. (TODO: summoned cards must not be return to hand)

Example: 

* *Choose a creature, return it to owner's hand*
* Funny example: *Aura: Whenever your opponent plays a creature card, return it to owner's hand* :)

### Shuffle In Deck
Puts a copy of the target card into player's deck.

Example:

* *Choose a creature, shuffle 2 copy of it into your deck*
* *Death: Shuffle destroyer card into your deck*
* *Death: Shuffle this card into your deck* (only transform can stop this madness :))

### Summon
