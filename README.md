# NavyCraft-Textures
Resource pack used by IronSeas and NavyCraft.

Branch `minecraft-26.4` is the pack for Minecraft 26.3 to 26.4.1, converted from the 1.12.2 pack on `master`.
Textures Mojang changed the layout of (horses, villagers, cows, pigs, rabbits and a few more) are not in it.

To use it, zip `assets`, `pack.mcmeta` and `pack.png` (not the folder around them) as `NavyCraft-Textures.zip`.

## Signs
Signs that do something in NavyCraft stand on a wood of their own, which this pack paints as an instrument board. The plugin writes
a symbol in front of the first line, which this pack paints as a picture (`textures/font/navycraft_signs.png`). Oak and poplar signs
and hanging signs are plain signs.

| Board | Wood | Looks like | Pictures for |
|---|---|---|---|
| Command | dark oak | polished wood, brass frame | ship, freeship, submarine, aircraft, helicopter, tank, base, helm, nav |
| Engine | spruce | dark steel, rivets, warm glow | engine, turbo |
| Gun | mangrove | gunmetal, red and white stripe | aa-gun, flak-gun, bofors, ciws |
| Fire | crimson | dark red, hazard stripes | firecontrol, tdc, remote firing, basecontrol, launcher |
| Radar | jungle | green screen with grid and sweep | radar, advancedradar, defenseradar, detector |
| Sonar | warped | teal screen with rings | sonar, activesonar, passivesonar, hfsonar, hydrophone |
| Dive | acacia | dark blue with a water line and depth marks | periscope, subdrive, ballasttanks, buoyancy |
| Signal | birch | grey radio panel with speaker slots | radio, jammer, warning system |
| Dock | cherry | navy board, white and navy frame | select, spawn, claim, claim2, clear, schematic |
| Training | bamboo | blackboard, yellow frame | start |
| Status | pale oak | slate panel with three lamps | members online, allies online, enemies online, last attack, active weapons |

All of it is painted by a script (`signs.py`) from the plugin's table, `SignKind.java`: a new kind of sign needs a picture there, then
run it again. Do not edit these pictures by hand.

## Ship blocks
Glazed terracotta is the ship builder's block. Ores and slime look as in Minecraft again. The names are in `lang/`; commands still take Minecraft's names.

| Glazed terracotta | Is a |
|---|---|
| white | Computer |
| light gray | Sonar Console |
| gray | Brass Dial |
| black | Electronics Rack |
| brown | White Air Vent |
| red | Black Air Vent |
| orange | Ammunition Crate |
| green | Supply Crate |
| lime | Control Panel |
| yellow | Hazard Stripes |
| magenta | Porthole |
| pink | Life Ring |
| cyan | Pipes |
| purple | Fuse Box |
| blue | Gauge Panel |
| light blue | Warhead Core |

The bone block is the periscope base. `shipblocks.py` paints the new ones and writes models and names.
