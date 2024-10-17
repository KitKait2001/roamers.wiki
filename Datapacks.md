# **Datapack Support**

## **Modifying Starting Gear**

Roamers, Bandits, and Player Descendants can have their starting gear modified through files!

The file specifies the Race of the NPC, so different races can have different starting gears.

Starting gear also specifies if the NPC is a baby, so baby NPCs have different gear than adults.

### Directory: 
* "data/roamers/start_gear/*your_file*.json"

### JSON File Structure: 
* "type": STRING - (ROAMER/BANDIT/PLAYER_DESCENDANT) 
* "race": STRING - (PLAINS/SAVANNA/DESERT/BADLANDS/ARTIC/JUNGLE/TAIGA/CHERRY) 
* "is_child": BOOLEAN - (true/false) 
* "inventory": List of Items
* "armors": Optional List of Equipment Slots and Items

### Example File:

The following file modifies an adult Plains Roamer to have upgraded starting tools and iron armor on spawn.

[plains_roamer_example.json](https://github.com/user-attachments/files/17416066/plains_roamer_example.json)

![plains_roamer_example](https://github.com/user-attachments/assets/b3d5de29-977c-4090-b226-76cd73fedae4)
