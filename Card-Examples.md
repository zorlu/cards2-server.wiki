You can use django's admin panel to create/edit/delete card and spells http://127.0.0.1:8000/admin/

## Simple Card

    from server.models import Card
    from app.fractal import Fractal
    from app import settings
    import os

    def generate_portrait(filename):
        output_dir = os.path.join("/path/to/client/", "img", "portraits")
        f = Fractal(490, 420, 1)
        return f.generate(filename, output_dir)

    card = Card()
    card.type = "creature"  # creature or spell
    card.cardset = "set10"
    card.title = "Corrupted Viking"
    card.hp = 1  # zero if its a spell card
    card.dp = 2  # zero if its a spell card
    card.mana = 2
    card.save()

    card.portrait = generate_portrait("{0}.png".format(card.key))
    card.save()
    print("CreatureCard created: {0}".format(card.title))

## Featured Card

    ...
    card.type = "creature"
    card.revenge = 2
    card.sacrifice = 1
    card.defender = True
    card.avengeme = True
    card.together = True
    card.save()

## Card with one spell

    from server.models import Spell
    
    spell = Spell()
    spell.spell_type = "hpdp"
    spell.target_key = "player:ground:selected"
    spell.trigger_key = "play"  # trigger_key play is only for spell cards.
    spell.hp = 1
    spell.dp = 1
    spell.desc = "Give +1/+1 to\na friendly creature."
    spell.save()

    ...
    card.type = "spell"
    card.save()
    card.spells.append(spell)  # ManyToManyField

## Card with multi spells

    spell_1 = Spell()
    spell_1.spell_type = "hpdp"
    spell_1.target_key = "player:ground:selected"
    spell_1.trigger_key = "deploy"  # trigger_key deploy is only for creature cards.
    spell_1.hp = 1
    spell_1.dp = 1
    spell_1.desc = "Give +1/+1 to\na friendly creature."
    spell_1.save()

    spell_2 = Spell()
    spell_2.spell_type = "draw"
    spell_2.target_key = "owner"  # owner of this card
    spell_2.trigger_key = "destroy"  # when this card dies
    spell_2.amount = 1
    spell_2.desc = "Death: Draw a card"
    spell_2.save()

    ...
    card.type = "creature"
    card.save()
    card.spells.append(spell_1)
    card.spells.append(spell_2)

## Card with Aura spell

    give_spell = Spell()
    give_spell.spell_type = "dp"
    give_spell.dp = 1
    give_spell.target_key = "aura:owner"  # who will get +1 Attack
    give_spell.trigger_key = "auraPlay"  # whenever server triggers "onauraPlay"
    give_spell.aura_condition = str({
        'card.type': "creature",  # must be a creature card
        'card.player': "player"   # who play this creature card (player=me) could be opponent as well
    })
    give_spell.save()

    main_spell = Spell()
    main_spell.spell_type = "aura"
    main_spell.target_key = "self"  # i am the aura owner
    main_spell.trigger_key = "deploy"
    main_spell.desc = "Whenever you play\ncreature, gain +1 Attack"
    main_spell.aura_give = give_spell
    main_spell.save()

    ...
    card.type = "creature"
    card.save()
    card.spells.append(main_spell)