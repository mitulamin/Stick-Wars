# Stick Wars moves

Five combat styles. Each style has 5 punches, 5 kicks, and 3 weapons. A fighter picks one style and one of that style's weapons before the match. The other two weapons stay on this list until a later map decides how weapons are found.

Mythical is the dragon and wyvern style. Elemental moves are tied to fire, water, wind, earth, lightning, or ice. The other styles stay on one theme each.

## How a style shows up in a fight

The attack button walks a repeating string: punch, punch, kick, punch, kick, weapon. Punch names and kick names advance through the five, including on a whiff, and they start again at the first name each match. The weapon slot always uses the weapon that fighter picked.

White and Red are passive classes, so their ability key fires that same weapon as a heavier weapon-art. The other classes use the ability key for the class ability, and they still swing the weapon on every sixth attack.

| Kind | Base damage | Reach | Cooldown | Hitstun |
| --- | --- | --- | --- | --- |
| Punch | 8 | 62 | 0.42s | 0.12s |
| Kick | 9 | 76 | 0.46s | 0.14s |
| Weapon, in the string | 13 | 90 | 0.58s | 0.18s |
| Weapon-art, ability key | 15 | 96 | 1.35s | 0.20s |

Reach, knockback, and damage are then modified by the style. Supernatural also adds 12 reach to every strike. Damage is rounded to the nearest tenth after Strength, Defence, and the class passive. The full order is in [ASSUMPTIONS.md](ASSUMPTIONS.md).

The same index is the same power in every style. The name carries the theme. The last move in each list hits a little harder.

| Index | Punch | Kick | Weapon |
| --- | --- | --- | --- |
| 1 | ×1.00 | ×1.00 | ×1.00 |
| 2 | ×1.00 | ×1.00 | ×1.04 |
| 3 | ×1.00 | ×1.02 | ×1.08 |
| 4 | ×1.04 | ×1.06 | |
| 5 | ×1.08 | ×1.10 | |

Style leans, kept small so the class still matters:

- Spiritual: all strikes ×1.08, and that fighter takes ×1.04. Pale gold rings.
- Supernatural: +12 reach and knockback ×1.15. A violet wisp and a faint second slash.
- Holy: incoming damage ×0.94. A halo and small sparks.
- Elemental: kicks ×1.12. The move's element sets the colour.
- Mythical: weapons ×1.15 and knockback ×1.10. Dragon-red arcs and horns.

## Spiritual

Inner force, temples, breath, and ancestors.

### Punches

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Still Palm | ×1.00 | An open hand from a still stance. | Pale gold streak |
| Temple Knuckle | ×1.00 | A knuckle strike taught in the temple yard. | Pale gold streak |
| Breath Fist | ×1.00 | The punch leaves on the exhale. | Pale gold streak |
| Third-Eye Jab | ×1.04 | Aimed from the point between the brows. | Pale gold streak |
| Ancestor Cross | ×1.08 | A crossing punch that calls the line of teachers. | Pale gold streak |

### Kicks

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Lotus Arc | ×1.00 | A rising kick in the shape of an opening lotus. | Pale gold arc |
| Silent Sole | ×1.00 | A quiet sole strike, more breath than noise. | Pale gold arc |
| Temple Roundhouse | ×1.02 | The roundhouse walked in the temple form. | Pale gold arc |
| Breath Wheel | ×1.06 | The leg wheels through on one breath. | Pale gold arc |
| Spirit Crescent | ×1.10 | A crescent kick left in the air like a spirit mark. | Pale gold arc |

### Weapons

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Prayer Staff | ×1.00 | The staff carried through walking prayer. | Wide pale gold arc |
| Incense Blade | ×1.04 | A short blade trailed like incense smoke. | Wide pale gold arc and a ring |
| Bell Chakram | ×1.08 | A thrown ring in the shape of a temple bell. | Wide pale gold arc and a ring |

## Supernatural

Ghosts, graves, curses, and things that should stay buried.

### Punches

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Hex Jab | ×1.00 | A jab that lays a small curse on the point of contact. | Violet streak, faint echo |
| Grave Knuckle | ×1.00 | A knuckle as cold as a headstone. | Violet streak, faint echo |
| Wraith Hook | ×1.00 | A hook that arrives a little after the arm. | Violet streak, faint echo |
| Curse Cross | ×1.04 | A crossing punch that seals a curse. | Violet streak, faint echo |
| Spectre Upper | ×1.08 | An uppercut from something standing behind the fist. | Violet streak, faint echo |

### Kicks

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Shade Sweep | ×1.00 | A low kick that travels like a shadow on the floor. | Violet arc, faint echo |
| Coffin Arc | ×1.00 | A rising kick with the weight of a closing lid. | Violet arc, faint echo |
| Phantom Roundhouse | ×1.02 | A roundhouse with a second, late image. | Violet arc, faint echo |
| Hex Crescent | ×1.06 | A crescent that leaves a curse-mark in the air. | Violet arc, faint echo |
| Grave Wheel | ×1.10 | A full wheel kick, like a stone rolling off a grave. | Violet arc, faint echo |

### Weapons

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Soul Scythe | ×1.00 | A scythe that cuts at the outline of a person. | Wide violet arc |
| Cursed Dagger | ×1.04 | A short blade that does not like to be sheathed. | Wide violet arc |
| Wraith Chain | ×1.08 | A chain swung by a hand that is not quite there. | Wide violet arc, drawn a little larger |

## Holy

Oaths, dawn, chapels, and judgment.

### Punches

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Oath Jab | ×1.00 | A jab thrown like a spoken vow. | Warm gold streak and sparks |
| Radiant Knuckle | ×1.00 | A knuckle that flashes like struck light. | Warm gold streak and sparks |
| Hymn Hook | ×1.00 | A hook on the beat of a hymn. | Warm gold streak and sparks |
| Halo Cross | ×1.04 | A crossing punch under a ring of light. | Warm gold streak and sparks |
| Judgment Upper | ×1.08 | An uppercut meant as a verdict. | Warm gold streak and sparks |

### Kicks

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Chapel Sweep | ×1.00 | A low kick along a chapel step. | Warm gold arc and sparks |
| Dawn Arc | ×1.00 | A rising kick the colour of first light. | Warm gold arc and sparks |
| Pilgrim Roundhouse | ×1.02 | The roundhouse of a long walk to a shrine. | Warm gold arc and sparks |
| Aureole Crescent | ×1.06 | A crescent with a halo at the foot. | Warm gold arc and sparks |
| Vigil Wheel | ×1.10 | A wheel kick held like a night watch. | Warm gold arc and sparks |

### Weapons

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Sun Spear | ×1.00 | A spear tipped with daylight. | Wide warm gold arc and sparks |
| Relic Sword | ×1.04 | A sword kept as a relic, not as an ornament. | Wide warm gold arc and sparks |
| Choir Bell | ×1.08 | A bell swung hard enough to be a weapon. | Wide warm gold arc and sparks |

## Elemental

One element per move: fire, water, wind, earth, and lightning. The glaive is ice, the cold side of water.

### Punches

| Move | Power | Element | Link | Visual |
| --- | --- | --- | --- | --- |
| Ember Jab | ×1.00 | Fire | A jab that sheds embers. | Orange streak, sparks rise |
| Tide Knuckle | ×1.00 | Water | A knuckle with the push of a tide. | Blue streak, drops fall |
| Gale Hook | ×1.00 | Wind | A hook that arrives on a gust. | Pale green streak, sideways bits |
| Stone Cross | ×1.04 | Earth | A crossing punch with the weight of stone. | Ochre streak, heavy chips |
| Storm Upper | ×1.08 | Lightning | An uppercut that cracks like a storm. | Yellow streak, sparks rise |

### Kicks

| Move | Power | Element | Link | Visual |
| --- | --- | --- | --- | --- |
| Cinder Sweep | ×1.00 | Fire | A low kick that drags cinders. | Orange arc, sparks rise |
| Ripple Arc | ×1.00 | Water | A rising kick that leaves a ripple. | Blue arc, drops fall |
| Squall Roundhouse | ×1.02 | Wind | A roundhouse inside a squall. | Pale green arc |
| Quake Crescent | ×1.06 | Earth | A crescent that hits like a small quake. | Ochre arc, heavy chips |
| Bolt Wheel | ×1.10 | Lightning | A wheel kick that snaps like a bolt. | Yellow arc, sparks rise |

### Weapons

| Move | Power | Element | Link | Visual |
| --- | --- | --- | --- | --- |
| Magma Axe | ×1.00 | Fire | An axe head that stays hot. | Wide orange arc, sparks rise |
| Frost Glaive | ×1.04 | Ice | A glaive rimed with frost. | Wide ice-blue arc, drops fall |
| Storm Maul | ×1.08 | Lightning | A maul that lands with thunder. | Wide yellow arc, sparks rise |

Elemental kicks also take the style's ×1.12. The other elemental strikes do not.

## Mythical

Dragons and wyverns: scale, fang, wing, tail, and horn.

### Punches

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Scale Jab | ×1.00 | A jab as blunt as a dragon's scale. | Dragon-red streak |
| Wyvern Knuckle | ×1.00 | A knuckle named for the smaller, meaner wyvern. | Dragon-red streak |
| Fang Hook | ×1.00 | A hook that bites like a fang. | Dragon-red streak |
| Drake Cross | ×1.04 | A crossing punch like a drake turning its head. | Dragon-red streak |
| Roar Upper | ×1.08 | An uppercut on the beat of a roar. | Dragon-red streak |

### Kicks

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Tail Sweep | ×1.00 | A low kick in the path of a tail. | Dragon-red arc |
| Wing Arc | ×1.00 | A rising kick with the shape of a wing. | Dragon-red arc |
| Claw Roundhouse | ×1.02 | A roundhouse that rakes like a claw. | Dragon-red arc |
| Wyrm Crescent | ×1.06 | A crescent from the older, longer wyrm. | Dragon-red arc |
| Sky-Drake Wheel | ×1.10 | A wheel kick like a drake turning in the air. | Dragon-red arc |

### Weapons

| Move | Power | Link | Visual |
| --- | --- | --- | --- |
| Dragonfang Blade | ×1.00 | A blade forged in the shape of a dragon's tooth. | Wide dragon-red arc and a gold inner arc |
| Wyvern Lance | ×1.04 | A lance for a rider who is not coming back. | Wide dragon-red arc and a gold inner arc |
| Drake Horn | ×1.08 | A horn swung as a club. | Wide dragon-red arc and a gold inner arc |

Mythical weapons also take the style's ×1.15, and their knockback is ×1.10. In the finishing scene, the winner's equipped weapon is the move that is named.
