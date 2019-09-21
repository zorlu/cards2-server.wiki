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
