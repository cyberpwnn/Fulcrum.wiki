Take advantage of fulcrum adapters. They have direct references to commonly needed NMS functions, packets, and much more.

### Getting the Adapter
Simple stuff here
```java
IAdapter a = Fulcrum.adapter;
```

## Packets
No, this is not a fully abstracted super hd over the top packet api. Dont expect everything. But if you arent trying to break something fubar, using the adapter is usually much faster than using protocollib (even with packet wrappers).

##### Send Packets
```java
a.sendPacket(Object packet, Player p) // Send a packet to a player
a.sendPacket(Object packet, Location l) // Send packets to players in view of L (view distance)
a.sendPacket(Object packet, Chunk c) // Or use chunks if you cant get a location
a.sendPacket(Object packet) // Send it to everyone
sendPacket(World world, Object packet) // Send to all in world
```

##### Useful Packets
There are several packets you can send without having to directly construct a packet
```java
// Notify players that an entity exists (fixes untracked entities)
notifyEntity(Entity e, Player p)
notifyEntity(Entity e)

// Send unload chunk
sendUnload(Chunk c, Player p)
sendUnload(Chunk c)

// Send reload chunk (unloads then sends chunk map
sendReload(Chunk c, Player p)
sendReload(Chunk c)

// Send Chunk Section
sendChunkSection(Chunk c, int bitmask, Player p);
sendChunkSection(Chunk c, int section);

// Basic stuff
sendActionBar(String s, Player p)
sendTitle(String t, String s, int i, int s, int o, Player p)
sendTabHeaderFooter(String header, String footer, Player p)
sendMessage(String s, Player p)
sendSystemMessage(String s, Player p) // Ignores hide chat in client

// Other stuff
pickup(Entity who, Entity item) // Send pickup effect as WHO picked up ITEM
sendCrack(Block b, double progress) // Send block crack effect as entity 0
resetSpawnerRotation(Location block) // Resend tileentity data for spawner to reset it's rotation (or try really hard to)

// Resource packs
sendResourcePackPacket(Player p, String url, byte[] hash)
sendResourcePackPacket(Player p, String url);
sendResourcePack(Player p, String url)
sendResourcePack(Player p, ResourcePack pack)
sendResourcePackWeb(Player p, String pack)
sendResourcePackPrepare(Player p, Runnable r)
```

## Block Queue
Superfast blocks

##### Adapter Style
Set blocks fast
```java
IAdapter a = Fulcrum.adapter;
a.setBlock(Location l, new BlockType(Material m, int data));
```

##### Adapter Style with block Physics
Need physics that isnt slow as fuck?
```java
IAdapter a = Fulcrum.adapter;
a.pushPhysics(); // track block changes and apply physics to them later
a.setBlock(Location l, new BlockType(Material m, int data));
a.popPhysics(); // take tracked blocks and queue physics changes (deduplicates)
```

##### FastInstance Style
It's pretty cool
```java
World slowWorld = Bukkit.getWorld("someWorld");
Chunk slowChunk = slowWorld.getChunkAt(0, 0);
Block slowBlock = slowChunk.getBlock(0, 0, 0);

FastWorld world = Fulcrum.faster(slowWorld);
FastChunk chunk = Fulcrum.faster(slowChunk);
FastBlock block = Fulcrum.faster(slowBlock);
// or just FastChunk c = world.getChunkAt(0, 0);

block.setType(Material.GLASS); // Fast Block, Chunk, and World all implement Bukkit's interfaces. Queued via the adapter
```

##### Other Stuff
It can be useful
```java
Fulcrum.adapter.applyPhysics(Block someBlock);
```