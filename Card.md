# Card
server.Card is virtual version of the models.Card. Can be creature (can go to the ground) or spell (play then go to graveyard)

* ### Creature Cards
  `models.Card.type == "creature"`
Goes to the ground/battlefield after playing.

* ### Spell Cards
  `models.Card.type == "spell"`
Goes to the graveyard after playing.