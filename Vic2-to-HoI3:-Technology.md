Technology mostly maps directly from Vic2 to HoI3. The mappings are defined in tech_mapping.txt, with the following default setup. Note that there are often several ways to unlock a specific HoI3 technology, and that unlocking an HoI3 technology does not require unlocking the earlier versions of that technology.

|Vic2 Technology|HoI3 Technologies|
|---------------|--------------|
|Infiltration|Militia Small Arms 1918|
||Militia Support 1918|
||Militia Guns  1918|
||Infantry (activation)|
||Elastic Defence  1918|
|Low Echelon Fire Support|Militia 1918|
||Cavalry 1918|
||Infantry 1918|
|Tank Experiments|Light Tank Brigade 1918|
|Tank Exploits|Light Tank Brigade 1918|
||Light Tank Engine 1918|
|Modern Army Doctrine|Engineer Brigade (activation)|
|Firepower vs Mobility|Mobile Warfare 1918|
||Militia 1934|
||Cavalry 1934|
||Infantry 1936|
|Grand Battle Plan vs Superior Firepower|Mountain Infantry 1918|
||Tactical Command Structure 1918|
||Delay Doctrine 1918|
||Integrated Support Doctrine 1918|
||Infantry Warfare 1918|
||Special Forces 1918|
||Mass Assault 1918|
|Human Wave vs Spearhead|Marine Infantry 1937|
||Operational Level Organisation 1918|
||Large Front 1918|
||Guerilla Warfare 1918|
||People's Army 1918|
|Bolt Action Rifles|Cavalry Small Arms 1918|
||Infantry 1918|
||Infantry 1918|
||Infantry 1918|
|Modern Divisional Structure|Cavalry Support 1918|
||Cavalry Guns 1918|
||Small Arms Technology 1918|
|Inter-war Infantry|Small Arms Technology 1936|
||Infantry Guns 1936|
|Inter-war Cavalry|Cavalry Small Arms 1934|
||Cavalry Guns 1934|
|Rear Area Dumps|Cavalry Support 1934|
||Infantry Support 1936|
||Militia Support 1934|
|Indirect Artillery Fire|Art Barrel & Ammo 1918|
||Art Carriage & Sights 1918|
|Heavy Armament Dunno|Light Tank Brigade 1918|
||AT Barrel & Sights 1918|
||AT Ammo & Muzzle 1918|
|Tankette|Light Tank Gun 1918|
||Light Tank Armour 1918|
||Light Tank Reliability 1918|
|Light Tank|Light Tank Gun 1936|
||Light Tank Armour 1936|
||Light Tank Engine 1936|
||Light Tank Reliability 1936|
||Tank  Brigade 1936|
||Tank Gun 1936|
||Tank Armour 1936|
||Tank Engine 1936|
||Tank Reliability 1936|
|Armoured  Cars|Armored Car Armour 1918|
||armored_car_gun = 1		# 1918|
|anti_aircraft_artillery|aa_barrell_ammo = 1		# 1918|
||aa_carriage_sights = 1		# 1918|
|improved_anti_aircraft_artillery |aa_barrell_ammo = 2		# 1936|
||aa_carriage_sights = 2		# 1936|
||light_artillery|art_barrell_ammo = 2		# 1932|
||art_carriage_sights = 2		# 1932|
|medium_artillery|art_barrell_ammo = 3		# 1934|
||art_carriage_sights = 3		# 1934|
|heavy_artillery|art_barrell_ammo = 4		# 1936|
||art_carriage_sights = 4		# 1936|
|military_directionism		# Army Science 1900||
|army_political_lobbying||
|army_military_political_decision_making ||
|army_local_military_government ||
|aeronautics			# Army Science 1914||
|early_interwar_bombers |twin_engine_aircraft_design = 1	# 1918|
||bomber_targerting_focus = 1	# 1918|
|late_interwar_bombers|	basic_aeroengine = 1		# 1936|
||basic_medium_fueltank = 1	# 1936|
||basic_twin_engine_airframe = 1	# 1936|
||bomber_targerting_focus = 2	# 1936|
|early_interwar_fighters|single_engine_aircraft_design = 1 # 1918|
|fighter_targerting_focus = 1	# 1918|
|late_interwar_fighters |basic_aeroengine = 1		# 1936|
||basic_small_fueltank = 1	# 1936|
||basic_single_engine_airframe = 1 # 1936|
|t_air_superiority|basic_aircraft_machinegun = 1	# 1936|
||fighter_pilot_training = 1	# 1918|
||interception_tactics = 1	# 1918|
|flying_circus_doctrine |fighter_pilot_training = 1	# 1918|
||fighter_targerting_focus = 2	# 1936|
|force_substitution_doctrine|fighter_groundcrew_training = 1	# 1918|
||fighter_ground_control = 1	# 1918|
||basic_four_engine_airframe = 1	# 1936|
|battlefield_destruction_doctrine|basic_bomb = 1			# 1936|
||cas_pilot_training = 1		# 1918|
||cas_groundcrew_training = 1	# 1918|
||ground_attack_tactics = 1	# 1918|
||forward_air_control = 1		# 1918|
||battlefield_interdiction = 1	# 1918|
|operational_destruction_doctrine |basic_bomb = 1			# 1936|
||bomber_targerting_focus = 2	# 1936|
||tac_pilot_training = 1		# 1918|
||tac_groundcrew_training = 1	# 1918|
||logistical_strike_tactics = 1	# 1918|
||installation_strike_tactics = 1	# 1918|
||airbase_strike_tactics = 1	# 1918|
||tactical_air_command = 1	# 1918|
|strategic_destruction_doctrine |basic_bomb = 1			# 1936|
||basic_four_engine_airframe = 1	# 1936|
||basic_strategic_bomber = 1	# 1937|
||heavy_bomber_pilot_training = 1	# 1918|
||heavy_bomber_groundcrew_training = 1 # 1918|
||strategic_bombardment_tactics = 1 # 1918|
||strategic_air_command = 1	# 1918|
|army_nco_training		# Army Leadership 1900|operational_level_command_structure = 1 # 1918|
|great_war_experience		# Army Leadership 1919|central_planning = 1		# 1918|
||operational_level_command_structure = 2 # 1936|
||engineer_brigade_activation = 1	# 1935|
|high_sea_battle_fleet		# Navy Doctrine 1900|destroyer_technology = 1	# 1918|
|offensive_attitude||
|defensive_attitude||
|modern_naval_doctrine		# Navy Doctrine 1919|sea_lane_defence = 1		# 1936|
||fleet_auxiliary_carrier_doctrine = 1 # 1936|
||fleet_auxiliary_submarine_doctrine = 1 # 1936|
|decisive_firepower_doctrine||
|naval_firepower_doctrine ||
|steam_turbine_ships		# Ship Construction 1900|destroyer_technology = 1	# 1918|
||destroyer_armament = 1		# 1918|
||destroyer_engine = 1		# 1918|
||lightcruiser_technology = 1	# 1918|
||lightcruiser_armament = 1	# 1918|
||lightcruiser_engine = 1		# 1918|
||heavycruiser_technology = 1	# 1918|
||heavycruiser_armament = 1	# 1918|
||heavycruiser_engine = 1		# 1918|
||submarine_technology = 1	# 1918|
||submarine_antiaircraft = 1	# 1918|
||submarine_engine = 1		# 1918|
||submarine_hull = 1		# 1918|
||submarine_torpedoes = 1		# 1918|
|dreadnoughts|battlecruiser_technology = 1	# 1918|
||battlecruiser_engine = 1	# 1918|
||battlecruiser_armour = 1	# 1918|
||battleship_technology = 1 	# 1918|
||battleship_engine = 1		# 1918|
||battleship_armour = 1		# 1918|
||capitalship_armament = 1	# 1918|
|oil_driven_ships		# Ship Construction 1919|destroyer_armament = 2		# 1934|
||destroyer_antiaircraft = 1	# 1918|
||destroyer_engine = 2		# 1934|
||destroyer_armour = 2		# 1934|
||cag_development = 1		# 1918|
||escort_carrier_technology = 1	# 1918|
||carrier_technology = 1		# 1918|
||carrier_antiaircraft = 1	# 1918|
||carrier_engine = 1		# 1918|
||carrier_armour = 1		# 1918|
||carrier_hanger = 1		# 1918|
||submarine_technology = 2	# 1934|
||submarine_antiaircraft = 2	# 1934|
||submarine_engine = 2		# 1934|
||submarine_hull = 2		# 1934|
||submarine_torpedoes = 2		# 1934|
|advanced_cruisers|lightcruiser_armament = 2	# 1934|
||lightcruiser_engine = 2		# 1934|
||lightcruiser_armour = 2		# 1934|
||lightcruiser_antiaircraft = 1	# 1918|
||heavycruiser_armament = 2	# 1934|
||heavycruiser_engine = 2		# 1934|
||heavycruiser_armour = 2		# 1934|
||heavycruiser_antiaircraft = 1	# 1918|
|modern_cruisers|lightcruiser_armament = 3	# 1936|
||lightcruiser_engine = 3		# 1936|
||lightcruiser_antiaircraft = 2	# 1934|
||heavycruiser_armament = 3	# 1936|
||heavycruiser_engine = 3		# 1936|
||heavycruiser_antiaircraft = 2	# 1934|
|advanced_battleships|battlecruiser_antiaircraft = 1	# 1918|
||battlecruiser_engine = 2	# 1934|
||battlecruiser_armour = 2	# 1934|
||battleship_antiaircraft = 1	# 1918|
||battleship_engine = 2		# 1934|
||battleship_armour = 2		# 1934|
||capitalship_armament = 2	# 1934|
|modern_battleships|battlecruiser_antiaircraft = 2	# 1934||
||battlecruiser_engine = 3	# 1936|
||battlecruiser_armour = 3	# 1936|
||battleship_antiaircraft = 2	# 1934|
||battleship_engine = 3		# 1936|
||battleship_armour = 3		# 1936|
|advanced_naval_design		# Navy Engineering 1900||
|on_board_recon_aircraft||
|gun_hydraulics||
|heavy_armour_plates|destroyer_armour = 1		# 1918|
||lightcruiser_armour = 1		# 1918|
||heavycruiser_armour = 1		# 1918|
|large_hull_form||
|modern_naval_design		# Navy Engineering 1919||
|wireless|electronic_mechanical_egineering = 1 # 1926|
||radio_technology = 1		# 1930|
||radio_detection_equipment = 1	# 1936|
||radio = 1			# 1936|
|advanced_fire_control|electronic_mechanical_egineering = 1 # 1926|
||census_tabulation_machine = 1	# 1936|
||mechnical_computing_machine = 1	# 1938|
|15_inch_main_armament|capitalship_armament = 3	# 1936|
|naval_directionism		# Navy Science 1900||
|political_lobbying||
|military_political_decision_making||
|local_military_government||
|naval_integration		# Navy Science 1919||
|war_gamming||
|combined_arms_planning||
|naval_nco_training		# Navy Leadership 1900||
|literate_ncos||
|nco_combat_station_training||
|nco_tactical_training||
|modern_naval_training		# Navy Leadership 1919||
|amphibious_warfare_training||
|naval_exercises||
|electrical_power_generation	# Industry Power 1900|agriculture = 1			# 1918|
|direct_current|agriculture = 2			# 1932|
|alternating_current|agriculture = 3			# 1934|
|polyphase_system|agriculture = 2			# 1932|
||electronic_mechanical_egineering = 1 # 1926|
||radio_technology = 1		# 1930|
||census_tabulation_machine = 1	# 1936|
|shift_work			# Industry Mechanization 1900|construction_engineering = 1	# 1918|
||industral_production = 2	# 1932|
|electric_furnace 		# Industry Metallurgy 1900|raremetal_refinning_techniques = 1 # 1936|
|stainless_steel|steel_production = 1 		# 1936|
|integral_rail_system 		# Industry Infrastructure 1898|coal_processing_technologies = 1 # 1936|
|limited_access_roads 		# Industry Infrastructure 1919|supply_transportation = 1	# 1936|
||supply_organisation = 1		# 1936|
|synthetic_polymers 		# Industry Chemistry 1919|oil_to_coal_conversion = 1	# 1936|
|rayon|rocket_tests = 1		# 1936|
|bakelite|oil_refinning = 1		# 1936|
|organizational_development	# Commerce Organization 1900|industral_efficiency = 1	# 1918|
|i_scientific_management|industral_efficiency = 2	# 1932|
|human_resource_development|industral_efficiency = 3	# 1934|
|social_alienation		# Culture (Social Thought) 1900|education = 1			# 1936|
|the_revolt_of_the_masses|education = 2			# 1938|
|the_decline_of_the_west_and_the_lost_generation|education = 2			# 1938|
|mass_politics			# Culture (Political Thought) 1900||
|the_doctrine_of_fascism|civil_defence = 1		# 1936|
|paramilitary_groups|militia_smallarms = 2		# 1934|
||militia_support = 2		# 1934|
||militia_guns = 2		# 1934|
||militia_at = 2			# 1934|
|the_police_state|civil_defence = 1		# 1936|
|behaviorism			# Culture (Psychology) 1900||
|mass_advertising|electronic_mechanical_egineering = 1 # 1926|
||radio_technology = 1		# 1930|
||census_tabulation_machine = 1	# 1936|
|national_radio_networks|electronic_mechanical_egineering = 1 # 1926|
||radio_technology = 1		# 1930|
||radio_detection_equipment = 1	# 1936|
||radio = 1			# 1936|
|the_talkies||


##Links
[[Vic2 To Hoi3|Vic2 To Hoi3]]  
[[Home]]