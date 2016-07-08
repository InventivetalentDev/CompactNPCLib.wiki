# How to create NPCs

## Registry
Start by creating a [NPCRegistry](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/registry/NPCRegistry.html) via [`NPCLib#createRegistry(Plugin)`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/NPCLib.html#createRegistry-org.bukkit.plugin.Plugin-)

## Regular NPCs
Call [`NPCRegistry#spawnNPC(Location, Class)`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/registry/NPCRegistry.html#spawnNPC-org.bukkit.Location-java.lang.Class-) to spawn a regular (non-player) NPC.  
**Note:** This method can't spawn player NPCs, use the method below.

## Player NPCs
Call [`NPCRegistry#spawnPlayerNPC(Location, Class, UUID, String)`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/registry/NPCRegistry.html#spawnPlayerNPC-org.bukkit.Location-java.lang.Class-java.util.UUID-java.lang.String-) to spawn a player NPC.