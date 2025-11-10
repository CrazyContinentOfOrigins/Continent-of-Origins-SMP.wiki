# Human

**Description:** A regular human. Your ordinary Minecraft experience awaits.  
**Icon:** 🧑 `minecraft:player_head`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| — | — | Humans have no special abilities. | — |


# Arachnid

**Description:** Their climbing abilities and the ability to trap their foes in spiderweb make the Arachnid perfect hunters.  
**Icon:** 🕸️ `minecraft:cobweb`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Climbing** | — | Allows the player to climb walls like a spider. | — |
| **Master of Webs** | `cooldown-duration: 120` | Ability to trap foes in spider webs, slowing them down. | — |
| **Carnivore** | `consume_and_poison: false`<br>`meat: porkchop, cooked_porkchop, beef, cooked_beef, chicken, cooked_chicken, rabbit, cooked_rabbit, mutton, cooked_mutton, rabbit_stew, cod, cooked_cod, tropical_fish, salmon, cooked_salmon, pufferfish` | The Arachnid can eat meat normally and isn’t poisoned for consuming it. | — |
| **Fragile** | `attribute-modifier: operation: ADD_NUMBER, expression: x` | Slightly reduces durability or health scaling, making the Arachnid more fragile. | — |
| **Arthropod** | `apply_slowness: true` | Slows down enemies hit with Bane of Arthropods when the target has the Arthropod ability. | — |

# Avian

**Description:** The Avian race has lost their ability to fly a long time ago. Now these peaceful creatures can be seen gliding from one place to another.  
**Icon:** 🪶 `minecraft:feather`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Slow Falling** | — | Reduces fall speed, allowing for safe gliding from heights. | — |
| **Fresh Air** | `minimum_altitude: 86` | Requires a minimum altitude to sleep; reflects the Avian’s preference for high places. | — |
| **Tailwind** | `attribute-modifier: operation: MULTIPLY_SCALAR_1, expression: x` | Increases movement speed while gliding. | — |
| **Lay Eggs** | — | Avian can lay eggs, which may be used for reproduction or gameplay mechanics. | — |
| **Vegetarian** | `consume_and_poison: false`<br>`meat: porkchop, cooked_porkchop, beef, cooked_beef, chicken, cooked_chicken, rabbit, cooked_rabbit, mutton, cooked_mutton, rabbit_stew, cod, cooked_cod, tropical_fish, salmon, cooked_salmon, pufferfish, rotten_flesh, spider_eye` | Avian cannot eat meat without being poisoned; they are peaceful herbivores. | — |
| **Like Air** | — | Represents the Avian’s affinity with open air and gliding, possibly providing buffs in open environments. | — |

# Blazeborn

**Description:** Late descendants of the Blaze, the Blazeborn are naturally immune to the perils of the Nether.  
**Icon:** 🔥 `minecraft:blaze_powder`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Fire Immunity** | — | Blazeborn cannot take damage from fire or lava. | — |
| **Nether Spawn** | — | Spawns naturally in the Nether dimension. | — |
| **Burning Wrath** | `damage_increase: 3` | Increases damage dealt when on fire. | — |
| **Hotblooded** | — | Possibly increases attack speed or aggression when in heat/fire conditions. | — |
| **Water Vulnerability** | `damage_amount: 1` | Takes damage when in contact with water. | — |
| **Flame Particles** | `frequency: 4` | Emits flame particles around the player. | — |
| **Damage From Snowballs** | `damage_amount: 3, knockback: true` | Snowballs deal damage and knockback. | — |
| **Damage From Potions** | `damage_amount: 2` | Takes damage when drinking potions. | — |

# Elytrian

**Description:** Often flying around in the winds, Elytrians are uncomfortable when they don't have enough space above their head.  
**Icon:** 🪂 `minecraft:elytra`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Elytra** | `disable_disengage_trigger: true` | Can glide using an elytra; cannot disengage by double-tapping. | — |
| **Launch Into Air** | `launch_strength: 2.0, cooldown-duration: 600` | Launches the player into the air for mobility. | `type: SNEAK_ON, conditions: [GLIDING]` |
| **Aerial Combatant** | `damage_multiplier: 2.0` | Deals extra damage while gliding. | — |
| **Light Armor** | `allowed_armor: [chainmail, leather, golden sets]` | Can only wear light armor (leather, chainmail, golden). | — |
| **Claustrophobia** | — | Uncomfortable or suffers debuffs when under low ceiling spaces. | — |
| **More Kinetic Damage** | — | Likely increases damage from falling or kinetic attacks. | — |

# Enderian

**Description:** Born as children of the Ender Dragon, Enderians are capable of teleporting but are vulnerable to water.  
**Icon:** 🟣 `minecraft:ender_pearl`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Throw Ender Pearl** | `cooldown-duration: 30` | Allows teleporting via ender pearls. | `type: LEFT_CLICK, conditions: [NO_BLOCK, EMPTY_HAND]` |
| **Water Vulnerability** | `damage_amount: 1` | Takes damage when in water. | — |
| **Pumpkin Hate** | `consume_and_poison: false` | Cannot eat pumpkin pie without being poisoned. | — |
| **Extra Reach** | — | Increases the player's reach for blocks and entities. | — |
| **Ender Particles** | `frequency: 4` | Emits particles similar to Endermen effects. | — |
| **Damage From Potions** | `damage_amount: 2` | Takes damage when consuming potions. | — |

# Feline

**Description:** With their cat-like appearance, the Feline scare creepers away. With the dexterity of cats, they always land safely on their feet.  
**Icon:** 🟠 `minecraft:orange_wool`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| **Fall Immunity** | — | Immune to fall damage. | — |
| **Sprint Jump** | `jump_strength: 1` | Jump higher when sprinting. | — |
| **Velvet Paws** | — | Reduces noise when walking. | — |
| **Nine Lives** | — | Can survive a fatal blow multiple times. | — |
| **Weak Arms** | `natural_stones: [minecraft:stone, minecraft:tuff, minecraft:granite, minecraft:diorite, minecraft:andesite, minecraft:sandstone, minecraft:smooth_sandstone, minecraft:red_sandstone, minecraft:smooth_red_sandstone, minecraft:deepslate, minecraft:blackstone, minecraft:netherrack]` | Cannot effectively break heavy blocks. | — |
| **Scare Creepers** | — | Creepers avoid the Feline. | — |
| **Cat Vision** | — | Night vision or improved low-light vision. | — |

# Merling

**Description:** These natural inhabitants of the ocean are not used to being out of the water for too long.  
**Icon:** 🐟 `minecraft:cod`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| Water Breathing | — | Can breathe underwater indefinitely. | — |
| Water Vision | — | Can see clearly underwater. | — |
| Aqua Affinity | — | Mines blocks faster underwater. | — |
| Swim Speed | — | Moves faster while swimming. | — |
| Like Water | — | Has affinity for water environments. | — |
| Aquatic | impaling_damage_increase: 2.5 | Deals extra damage per level of Impaling enchantment. | — |
| Conduit Power on Land | forced_compatibility: false | Works even on land without conflicting with other abilities. | — |
| Air from Potions | air_increase: 60 | Drinking a potion increases remaining air by 60. | — |

# Phantom

**Description:** As half-human and half-phantom beings, these creatures can switch between a Phantom and a normal form.  
**Icon:** 🦇 `minecraft:phantom_membrane`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| Phantomize | — | Allows transformation into Phantom form. | — |
| Phasing | — | Can move through certain blocks in Phantom form. | — |
| Invisibility | — | Becomes invisible when Phantomized. | — |
| Burn in Daylight | — | Takes damage when exposed to direct sunlight. | — |
| Hunger Over Time | hunger_rate: 1 | Slowly loses hunger while in Phantom form. | — |
| Fragile | — | Reduced health compared to normal humans. | — |
| Translucent | — | Appears partially see-through in Phantom form. | — |
| Phantomize Overlay | — | Visual overlay effect when Phantomized. | — |

# Shulk

**Description:** Related to Shulkers, the bodies of the Shulk are outfitted with a protective shell-like skin.  
**Icon:** 🐚 `minecraft:shulker_shell`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| Shulker Inventory | — | Can store extra items, similar to a shulker box. | — |
| Natural Armor | armor_value: medium | Has innate armor protection due to their shell. | — |
| Strong Arms | strength_bonus: +1 | Deals more melee damage. | — |
| No Shield | — | Cannot use shields effectively. | — |
| More Exhaustion | exhaustion_rate: +1 | Gets hungry faster than normal. | — |

# Creeper

**Description:** A remnant of an unexpected mistake, the Creeper blasts its way through its enemies.  
**Icon:** 💣 `minecraft:gunpowder`  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| Creeper Ally | — | Summons creeper allies to assist in combat. | — |
| Explosive | explosion_power: high | Can explode, dealing significant area damage. | — |
| Fear Cats | — | Scared of cats, avoids them. | — |
| No Shield | — | Cannot use shields effectively. | — |

# Drowned

**Description:** The dwellers of the deep ocean, they wield their tridents and attack the living that dare cross the ocean.  
**Icon:** ⚔️ `minecraft:trident`  
**Unchoosable:** Yes  

| Ability | Key Values / Settings | Description | Trigger |
|---------|---------------------|-------------|---------|
| Trident Expert | — | Skilled with tridents, dealing extra damage. | — |
| Water Vision | — | Can see clearly underwater. | — |
| Guardian Ally | — | Summons guardians to assist in combat. | — |
| Water Breathing | — | Can breathe underwater indefinitely. | — |
| Swim Speed | — | Moves faster while swimming. | — |
| Water Combatant | — | Enhanced combat abilities in water. | — |
| Undead | — | Has undead traits (vulnerable to sunlight, etc.). | — |
| Burn in Day | — | Takes damage when exposed to sunlight. | — |
| Zombie Hunger | — | Gradually loses hunger over time. | — |
| Zombie Touch | — | Deals damage by touching players. | — |
| Scare Villagers | — | Villagers flee when nearby. | — |
| Slowness | — | Reduced movement speed in water or land. | — |
| Land Slowness | — | Reduced movement speed on land. | — |
| Drowned Transform into Zombie | — | Transforms into a zombie on land. | — |
| Metamorphosis Temperature | — | Requires water to maintain form. | — |
| Carnivore | — | Can only eat meat to maintain health. | — |

