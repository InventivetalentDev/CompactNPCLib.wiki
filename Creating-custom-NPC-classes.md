# Overwriting/Adding custom entity classes  

NPCLib allows you to very easily overwrite NMS entity classes, modify their methods and listen for method calls.  


## The entity interface

Start by adding a new `interface` which will be implemented by the generated entity class. Make sure it extends [`NPCEntity`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/entity/NPCEntity.html)
```java
public interface EntityCustomExample extends NPCEntity {
}
```

### Accessing/Adding methods

If you want to make accessing the entity's methods easier, just add a method with the same signature (name, parameters) to the interface.  
You can also generate custom methods using the [`@ExtraMethod`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/annotation/ExtraMethod.html) annotation
```java
import org.inventivetalent.npclib.annotation.ExtraMethod;

public interface EntityCustomExample extends NPCEntity {

	@ExtraMethod("public void myCustomMethod(String aString, int anInt) {\n"
						 + "  System.out.println(\"myCustomMethod was called!\");\n"
						 + "}")
	void myCustomMethod(String aString, int anInt);

}
```

## The NPC class

Once you have the interface, create a `class` which extends [`NPCAbstract`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/npc/NPCAbstract.html). As its type parameters, specify the interface you just created and the bukkit entity interface for the entity.
```java
public class NPCCustomExample extends NPCAbstract<EntityCustomExample, ABukkitEntity> {
	public NPCCustomExample(EntityCustomExample npcEntity) {
		super(npcEntity);
	}
}
```
Finally add the [`@NPC`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/annotation/NPC.html) annotation to your class, to tell NPCLib how to spawn this NPC.
```java
@NPC(id = 6969,// The entity's minecraft ID
	 type = EntityType.BUKKIT_ENTITY,// Bukkit EntityType
	 bukkit = ABukkitEntity.class,// Bukkit entity class
	 nms = "NMSEntityClass",// NMS class name
	 entity = EntityCustomExample.class)// The entity interface we created
public class NPCCustomExample extends NPCAbstract<EntityCustomExample, ABukkitEntity> {
	public NPCCustomExample(EntityCustomExample npcEntity) {
		super(npcEntity);
	}
}
```  


## That's it! You're done!
*Yay*, you just created your custom NPC classes! Now just call the [`spawnNPC(Location, Class)`](http://ci.inventivetalent.org/job/CompactNPCLib/javadoc/org/inventivetalent/npclib/registry/NPCRegistry.html#spawnNPC-org.bukkit.Location-java.lang.Class-) method in the registry and provide your NPC class.  
Wasn't that easy? ;)