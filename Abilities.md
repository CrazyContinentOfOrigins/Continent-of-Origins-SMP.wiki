# Origins Abilities

| Ability ID | Key / Value | Trigger / Conditions |
|------------|------------|-------------------|
| pumpkin_hate | consume_and_poison: false | N/A |
| weak_arms | natural_stones: [minecraft:stone, minecraft:tuff, minecraft:granite, minecraft:diorite, minecraft:andesite, minecraft:sandstone, minecraft:smooth_sandstone, minecraft:red_sandstone, minecraft:smooth_red_sandstone, minecraft:deepslate, minecraft:blackstone, minecraft:netherrack] | N/A |
| fragile | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| fresh_air | minimum_altitude: 86 | N/A |
| vegetarian | consume_and_poison: false <br> meat: [minecraft:porkchop, minecraft:cooked_porkchop, minecraft:beef, minecraft:cooked_beef, minecraft:chicken, minecraft:cooked_chicken, minecraft:rabbit, minecraft:cooked_rabbit, minecraft:mutton, minecraft:cooked_mutton, minecraft:rabbit_stew, minecraft:cod, minecraft:cooked_cod, minecraft:tropical_fish, minecraft:salmon, minecraft:cooked_salmon, minecraft:pufferfish, minecraft:rotten_flesh, minecraft:spider_eye] | N/A |
| master_of_webs | cooldown-duration: 120 | N/A |
| tailwind | attribute-modifier: {operation: MULTIPLY_SCALAR_1, expression: x} | N/A |
| arthropod | apply_slowness: true | N/A |
| carnivore | consume_and_poison: false <br> meat: [minecraft:porkchop, minecraft:cooked_porkchop, minecraft:beef, minecraft:cooked_beef, minecraft:chicken, minecraft:cooked_chicken, minecraft:rabbit, minecraft:cooked_rabbit, minecraft:mutton, minecraft:cooked_mutton, minecraft:rabbit_stew, minecraft:cod, minecraft:cooked_cod, minecraft:tropical_fish, minecraft:salmon, minecraft:cooked_salmon, minecraft:pufferfish] | N/A |
| nine_lives | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| burn_in_daylight | burn_with_helmet: false | N/A |
| water_vulnerability | damage_amount: 1 | N/A |
| phantomize | minimum_food_level: 6 <br> disable_on_damage: false | trigger: {type: LEFT_CLICK, conditions: [NO_BLOCK, EMPTY_HAND]} |
| throw_ender_pearl | cooldown-duration: 30 | trigger: {type: LEFT_CLICK, conditions: [NO_BLOCK, EMPTY_HAND]} |
| air_from_potions | air_increase: 60 | N/A |
| light_armor | allowed_armor: [minecraft:chainmail_helmet, minecraft:chainmail_chestplate, minecraft:chainmail_leggings, minecraft:chainmail_boots, minecraft:leather_helmet, minecraft:leather_chestplate, minecraft:leather_leggings, minecraft:leather_boots, minecraft:golden_helmet, minecraft:golden_chestplate, minecraft:golden_leggings, minecraft:golden_boots] | N/A |
| damage_from_potions | damage_amount: 2 | N/A |
| damage_from_snowballs | damage_amount: 3 <br> knockback: true | N/A |
| burning_wrath | damage_increase: 3 | N/A |
| sprint_jump | jump_strength: 1 | N/A |
| aerial_combatant | damage_multiplier: 2.0 | N/A |
| elytra | disable_disengage_trigger: true | N/A |
| launch_into_air | launch_strength: 2.0 <br> cooldown-duration: 600 | trigger: {type: SNEAK_ON, conditions: [GLIDING]} |
| hunger_over_time | metabolism_increase: 0.812 | N/A |
| more_exhaustion | exhaustion_multiplier: 1.6 | N/A |
| aquatic | impaling_damage_increase: 2.5 | N/A |
| flame_particles | frequency: 4 | N/A |
| ender_particles | frequency: 4 | N/A |
| phasing | impassable_blocks: [minecraft:obsidian, minecraft:crying_obsidian, minecraft:bedrock] <br> give_blindness: true <br> phasing_speed: 0.1 | N/A |
| strong_arms | natural_stones: [minecraft:stone, minecraft:tuff, minecraft:granite, minecraft:diorite, minecraft:andesite, minecraft:sandstone, minecraft:smooth_sandstone, minecraft:red_sandstone, minecraft:smooth_red_sandstone, minecraft:deepslate, minecraft:blackstone, minecraft:netherrack] | N/A |
| shulker_inventory | drop_on_death: false <br> cooldown-duration: N/A | trigger: {type: RIGHT_CLICK_CHESTPLATE, conditions: []} |
| natural_armor | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| conduit_power_on_land | forced_compatibility: false | N/A |
| extra_reach_blocks | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| extra_reach_entities | attribute-modifier: {operation: ADD_NUMBER, expression: x} | N/A |
| burn_in_day | burn_with_helmet: true | N/A |
| daylight_sensitive | burn_with_helmet: true | N/A |
| undead | burn_with_helmet: true | N/A |
| witch_particles | frequency: 4 | N/A |

