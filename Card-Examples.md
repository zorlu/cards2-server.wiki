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
    spell_1.trigger_key = "play"  # trigger_key play is only for spell cards.
    spell_1.hp = 1
    spell_1.dp = 1
    spell_1.desc = "Give +1/+1 to\na friendly creature."
    spell_1.save()