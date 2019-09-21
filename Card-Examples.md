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
    card.spells.add(spell)  # ManyToManyField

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
    card.spells.add(spell_1)
    card.spells.add(spell_2)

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
    card.spells.add(main_spell)

## Card with summon spell

    spell = Spell()
    spell.spell_type = "summon"
    spell.target_key = "owner"  # must be a player
    spell.trigger_key = "destroy"  # destroy/deploy always points to "this card"
    spell.desc = "Death: Summon a\n2/1 Primitive Bowman."
    spell.summon = Card.objects.get(key="primitive-bowman")
    spell.save()

    ...
    card.type = "creature"
    card.save()
    card.spells.add(spell)

## Unique Card
You can create a special creature cards like Hearthstone's C'Thun so you can make it a spell target wherever it is.

For making this creature as a spell target, you must add it's key to SPELL_TARGET_KEYS in server.models.py (makemigrations and migrate ofcourse).
`('unique:karamurat', "unique:karamurat - (My Kara Murat)"),` is an example usage for targeting unique creature.

When you create your unique creature, its now time to create supporter creatures that enhances this unique creature.
Lets create an example unique creature and it's supporters with spells.

    # create unique creature
    ...
    card.type = "creature"
    card.title = "Goddess Of The Light"
    card.hp = 5
    card.dp = 5
    card.mana = 8
    card.cardset = "set10"  # not important
    card.save()  # this method will create slugified card.title as card.key

in this point, you must add auto-generated card.key into the SPELL_TARGET_KEYS in server.models.py

    # edit models.py
    ...
    ('unique:creature_goddess-of-the-light', "My Goddess Of The Light")
    ('aura:owner', "aura:owner"), 
    ...
    manage.py makemigrations
    manage.py migrate

ok continue 

    # supporter creature
    supporter = Card()
    supporter.type = "creature"
    supporter.title = "Servant Of The Light"
    supporter.hp = 2
    supporter.dp = 1
    supporter.mana = 2
    supporter.cardset = "set10"
    supporter.save()

    # supporter creature's spell
    spell = Spell()
    spell.spell_type = "hpdp"
    spell.target_key = "unique:creature_goddess-of-the-light"
    spell.trigger_key = "deploy"
    spell.desc = "Deploy: Give +2/+2 to your\nGoddess Of The Light (Wherever it is)"
    spell.hp = 2
    spell.dp = 2
    spell.save()

    supporter.spells.add(spell)

So if you have Goddess Of The Light in your deck, hand, ground, graveyard doesn't matter, when you play Servant Of The Light your unique card gets +2/+2.
