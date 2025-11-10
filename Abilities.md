# Origins Abilities

| Ability ID           | Description                                                                 | Key / Value                                                                                     | Trigger / Conditions |
|----------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|-------------------|
| pumpkin_hate          | Poisons the player when consuming pumpkin pie instead of preventing it.    | consume_and_poison: false                                                                       | N/A |
| weak_arms             | Recognizes natural stone blocks for special interactions.                   | natural_stones: [stone, tuff, granite, diorite, andesite, sandstone, smooth_sandstone, red_sandstone, smooth_red_sandstone, deepslate, blackstone, netherrack] | N/A |
| fragile               | Modifies player attributes to make them weaker.                              | attribute-modifier: {operation: ADD_NUMBER, expression: x}                                     | N/A |
| fresh_air             | Player must sleep above a minimum altitude.                                  | minimum_altitude: 86                                                                           | N/A |
| vegetarian            | Poisons the player when consuming meat instead of preventing it.            | consume_and_poison: false <br> meat: [porkchop, cooked_porkchop, beef, cooked_beef, chicken, cooked_chicken, rabbit, cooked_rabbit, mutton, cooked_mutton, rabbit_stew, cod, cooked_cod, tropical_fish, salmon, cooked_salmon, pufferfish, rotten_flesh, spider_eye] | N/A |
| master_of_webs        | Grants special web-related abilities with cooldown.                          | cooldown-duration: 120                                                                          | N/A |
| tailwind              | Increases movement speed via attribute modification.                         | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x}                               | N/A |
| arthropod             | Applies Slowness when hit by Bane of Arthropods.                             | apply_slowness: true                                                                            | N/A |
| carnivore             | Poisons the player when consuming non-meat instead of preventing it.        | consume_and_poison: false <br> meat: [porkchop, cooked_porkchop, beef, cooked_beef, chicken, cooked_chicken, rabbit, cooked_rabbit, mutton, cooked_mutton, rabbit_stew, cod, cooked_cod, tropical_fish, salmon, cooked_salmon, pufferfish] | N/A |
| nine_lives            | Modifies health to simulate multiple lives.                                  | attribute-modifier: {operation: ADD_NUMBER, expression: x}                                     | N/A |
| burn_in_daylight      | Determines whether player burns in daylight with helmet.                    | burn_with_helmet: false                                                                         | N/A |
| water_vulnerability   | Inflicts damage when in water.                                               | damage_amount: 1                                                                                | N/A |
| phantomize            | Allows Phantom Form if food level is sufficient; optional disable on damage.| minimum_food_level: 6 <br> disable_on_damage: false                                           | trigger: {type: LEFT_CLICK, conditions: [NO_BLOCK, EMPTY_HAND]} |
| throw_ender_pearl      | Lets player throw an Ender Pearl with cooldown.                              | cooldown-duration: 30                                                                           | trigger: {type: LEFT_CLICK, conditions: [NO_BLOCK, EMPTY_HAND]} |
| air_from_potions       | Increases air supply when drinking a potion.                                 | air_increase: 60                                                                                | N/A |
| light_armor            | Restricts equippable armor types.                                           | allowed_armor: [chainmail_helmet, chainmail_chestplate, chainmail_leggings, chainmail_boots, leather_helmet, leather_chestplate, leather_leggings, leather_boots, golden_helmet, golden_chestplate, golden_leggings, golden_boots] | N/A |
| damage_from_potions    | Inflicts damage when drinking potions.                                      | damage_amount: 2                                                                                | N/A |
| damage_from_snowballs  | Inflicts damage when hit by snowballs.                                      | damage_amount: 3 <br> knockback: true                                                          | N/A |
| burning_wrath          | Increases damage dealt when on fire.                                        | damage_increase: 3                                                                              | N/A |
| sprint_jump            | Grants Jump Boost when sprinting.                                           | jump_strength: 1                                                                                | N/A |
| aerial_combatant       | Multiplies damage when gliding.                                             | damage_multiplier: 2.0                                                                          | N/A |
| elytra                 | Prevents disengaging Elytra double-tap.                                     | disable_disengage_trigger: true                                                                | N/A |
| launch_into_air        | Launches player into air with cooldown.                                     | launch_strength: 2.0 <br> cooldown-duration: 600                                               | trigger: {type: SNEAK_ON, conditions: [GLIDING]} |
| hunger_over_time        | Increases hunger gradually.                                                | metabolism_increase: 0.812                                                                     | N/A |
| more_exhaustion         | Multiplies exhaustion rate.                                                | exhaustion_multiplier: 1.6                                                                     | N/A |
| aquatic                 | Increases damage from Impaling enchantment.                                 | impaling_damage_increase: 2.5                                                                  | N/A |
| flame_particles         | Generates flame particles at intervals.                                     | frequency: 4                                                                                   | N/A |
| ender_particles         | Generates Ender particles at intervals.                                     | frequency: 4                                                                                   | N/A |
| phasing                 | Allows phasing through some blocks; gives Blindness when blocked.           | impassable_blocks: [obsidian, crying_obsidian, bedrock] <br> give_blindness: true <br> phasing_speed: 0.1 | N/A |
| strong_arms             | Recognizes natural stone blocks for interactions.                           | natural_stones: [stone, tuff, granite, diorite, andesite, sandstone, smooth_sandstone, red_sandstone, smooth_red_sandstone, deepslate, blackstone, netherrack] | N/A |
| shulker_inventory       | Drops shulker items on death; activated via chestplate.                     | drop_on_death: false                                                                           | trigger: {type: RIGHT_CLICK_CHESTPLATE, conditions: []} |
| natural_armor           | Adds natural armor points.                                                 | attribute-modifier: {operation: ADD_NUMBER, expression: x}                                     | N/A |
| conduit_power_on_land   | Allows Conduit Power to work on land (less efficient).                     | forced_compatibility: false                                                                    | N/A |
| extra_reach_blocks      | Increases block reach.                                                     | attribute-modifier: {operation: ADD_NUMBER, expression: x}                                     | N/A |
| extra_reach_entities    | Increases entity reach.                                                    | attribute-modifier: {operation: ADD_NUMBER, expression: x}                                     | N/A |
| burn_in_day             | Burns player in daylight regardless of helmet.                              | burn_with_helmet: true                                                                         | N/A |
| daylight_sensitive      | Burns player in daylight regardless of helmet.                              | burn_with_helmet: true                                                                         | N/A |
| undead                  | Burns player in daylight regardless of helmet.                              | burn_with_helmet: true                                                                         | N/A |
| witch_particles         | Generates witch particles periodically.                                     | frequency: 4                                                                                   | N/A |


# Monster Origins Abilities

| Ability ID | Description | Key / Value | Trigger / Conditions |
|------------|-------------|------------|-------------------|
| explosive | Causes the user to explode when breaking blocks, damaging nearby entities. | break_blocks: true <br> cause_fire: false <br> health_lost: 8 <br> cooldown-duration: 300 | N/A |
| fear_cats | The user takes damage or is weakened when near cats. | weakness_strength: 0 | N/A |
| metamorphosis_temperature | Changes the user's speed depending on environmental temperature. | speed_multiplier: 1 | N/A |
| sense_movement | Detects nearby movement, including invisible entities. | glow_range: 16 <br> see_invisible: true | N/A |
| double_health | Doubles the user's maximum health. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| double_damage | Doubles the damage dealt by the user. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| sonic_boom | Releases a shockwave that deals area damage. | damage_dealt: 15 <br> cooldown-duration: 600 | N/A |
| trident_expert | Increases proficiency with tridents, improving damage and attack speed. | cooldown-duration: 400 <br> attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| zombie_hunger | Increases exhaustion rate when moving or attacking. | exhaustion_multiplier: 1.5 | N/A |
| apply_wither_effect | Applies the Wither effect to attacked enemies. | strength: 0 <br> duration: 200 | N/A |
| slowness_arrows | Arrows fired by the user inflict Slowness on targets. | weakness_duration: 600 <br> weakness_strength: 0 | N/A |
| apply_hunger_effect | Causes attacked enemies to receive Hunger. | effect_strength: 0 <br> effect_duration: 200 | N/A |
| skeleton_body | Provides bonuses or resistance typical of skeletons. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| slowness | Reduces the user's movement speed. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| land_slowness | Movement is slowed when on land. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| heat_slowness | Movement is slowed in hot environments. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| better_aim | Increases accuracy when using projectiles. | divergence: 0.0 | N/A |
| cold_slowness | Movement is slowed in cold environments. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| better_gold_armour | Increases defensive bonuses when wearing gold armor. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| better_gold_weapons | Gold weapons deal extra damage. | damage_multiplier: 2.5 | N/A |
| zombified_piglin_allies | Summons nearby zombified piglins to help in combat. | range: 32 | N/A |
| super_bartering | Improves trade outcomes with piglins. | minimum_amount: 1 <br> maximum_amount: 3 | N/A |

# Fantasy Origins Abilities

| Ability ID | Description | Key / Value | Trigger / Conditions |
|------------|-------------|------------|-------------------|
| bow_burst | Fires multiple arrows in quick succession. | arrow_count: 3 <br> cooldown_time: 7 | N/A |
| chime | Periodically regenerates health over time. | regeneration_time: 900 | N/A |
| double_health | Doubles maximum health. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| dragon_fireball | Launches a fireball dealing explosive damage. | cooldown_time: 30 <br> fireball_velocity: 1.2 | trigger: {type: RIGHT_CLICK, conditions: [HOLDING_SWORD]} |
| elegy | Grants passive damage or speed bonuses. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| end_crystal_healing | Heals user when near end crystals. | crystal_range: 48 | N/A |
| fortune_increaser | Increases tool fortune level for better loot. | fortune_increase: 2 | N/A |
| increased_arrow_damage | Arrows deal extra damage. | arrow_damage_increase: 3.0 | N/A |
| increased_arrow_speed | Arrows fly faster. | arrow_speed_multiplier: 2.0 | N/A |
| increased_cooldown | Reduces cooldown for certain abilities. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| increased_damage | All attacks deal extra damage. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| end_health | Boosts health when in The End dimension. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| end_strength | Boosts attack in The End. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| infinite_haste | Grants permanent Haste effect. | effect_level: 1 | N/A |
| land_weakness | Weakens the user when on land. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| land_health | Gain health bonuses when on land. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| land_slowness | Slower movement on land. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| moon_strength | Strength increases during nighttime or full moon. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| natural_armor | Increases passive armor rating. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| water_health | Health regeneration or bonus in water. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| water_strength | Attack strength increases in water. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| vampiric_transformation | Can transform into a vampire form with bonuses. | transformation_chance: 1.0 | N/A |
| water_sensitive | Takes extra damage from water. | damage_amount: 1 | N/A |
| stronger | Boosts all attack damage. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| solid_stance | Reduces knockback received. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| stiff | Slows movement or makes attacks slower. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| large_body | Increases size and health. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| small_body | Decreases size but increases agility. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |

# Mob Origins Abilities

| Ability ID | Description | Key / Value | Trigger / Conditions |
|------------|-------------|------------|-------------------|
| small_bug | Reduces size and health slightly. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| small_fox | Reduces size and increases agility. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| lower_totem_chance | Reduces chance of using totems effectively. | no_break_chance: 0.1 | N/A |
| stronger_snowballs | Snowballs deal knockback and extra damage. | do_knockback: true | N/A |
| bee_wings | Can fly short distances. | duration: 100 <br> cooldown-duration: 300 | N/A |
| stinger | Melee attacks poison enemies. | poison_duration: 60 <br> poison_strength: 0 | N/A |
| warped_fungus_eater | Gains speed and regeneration from consuming fungi. | speed_duration: 200 <br> speed_strength: 0 <br> food_increase: 1 <br> saturation_increase: 1.0 | N/A |
| sly | Increases evasion or stealth. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| timid_creature | Runs from threats and avoids combat. | range: 8.0 <br> attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| pillager_aligned | Friendly with pillagers, hostile to others. | golems_attack: true | N/A |
| small_weak | Decreases size and health. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| small_weak_knockback | Smaller, weaker knockback resistance. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| surface_slowness | Slows movement on land surfaces. | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| guardian_spikes | Deals damage to attackers (Thorns). | thorns_chance: 0.75 | N/A |
| prismarine_skin | Increases defense in ocean environments. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| frigid_strength | Gains attack strength in cold areas. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| better_berries | Consuming berries provides extra nutrition. | food_increase: 2 <br> saturation_increase: 1.0 | N/A |
| wolf_body | Gains wolf-like abilities or stats. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| item_collector | Automatically picks up nearby items. | radius: 2.5 | N/A |
| better_potions | Potions have increased effects or duration. | duration_multiplier: 2.0 | N/A |
| elder_magic | Can cast area magic effects with cooldown. | range: 5.0 <br> mining_fatigue_duration: 600 <br> mining_fatigue_strength: 1 <br> cooldown-duration: 600 | N/A |
| elder_spikes | Deals thorns damage to attackers. | thorns_chance: 0.75 | N/A |
| summon_fangs | Summons damaging fangs in front of the user. | fang_count: 16 <br> cooldown-duration: 600 | trigger: {type: LEFT_CLICK, conditions: [EMPTY_HAND]} |
| full_moon | Gains bonuses during full moon. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| full_moon_health | Health increases during full moon. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| full_moon_attack | Attack damage increases during full moon. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| wolf_pack | Summons allied wolves for combat. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| wolf_pack_attack | Wolf allies deal extra damage. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| zombie_hunger | Increases exhaustion when moving/attacking. | exhaustion_multiplier: 1.5 | N/A |
| melting | Gains or loses stats depending on heat. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| melting_speed | Movement speed changes with temperature. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| wolf_howl | Howling buffs nearby allies. | range: 5.0 <br> cooldown-duration: 900 | N/A |
| trident_expert | Improves trident attacks. | cooldown-duration: 400 <br> attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| flower_power | Heals or buffs when near flowers. | range: 3 <br> required_flowers: 3 <br> regeneration_strength: 0 | N/A |
| lava_walk | Can walk on lava without damage. | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| split | Splits into multiple smaller versions. | cooldown-duration: 600 | N/A |
| potion_action | Casts potion effects on command. | potion_duration: 200 <br> potion_strength: 0 <br> cooldown-duration: 600 | trigger: {type: LEFT_CLICK, conditions: [EMPTY_HAND]} |
