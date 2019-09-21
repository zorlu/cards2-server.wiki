# Card
server.Card is virtual version of the models.Card. Can be creature (can go to the ground) or spell (play then go to graveyard)

* ### Creature Cards
  `models.Card.type == "creature"`
Goes to the ground/battlefield after playing.

#### Features
  * **Defender:** like Hearthstone's Taunt, the difference is server will redirect target to a random defender cards.
  * **Avenge Me:** after this card dies (destroyer must be a creature), pick random friendly card to attack automatically to destoyer.
  * **Together:** pick a random friendly creature to attack together (picked card does not receive damage from the target)
  * **Revenge +n:** after this card receives damage (not via spell), gain "+n" amount of dp than counter attack.
  * **Sacrifice +n:** after this card dies, give "n" amount of hp to all other friendly creatures.


* ### Spell Cards
  `models.Card.type == "spell"`
Goes to the graveyard after playing. Must contains at least one spell.