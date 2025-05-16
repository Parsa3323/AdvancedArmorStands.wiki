# Introduction

for now we don't have a maven repo so you have to download the api file from the releases page
and add it as a maven dependency

You can get the api like this

```java
ArmorstandApi armorstandApi = Bukkit.getServicesManager().getRegistration(ArmorstandApi.class).getProvider();
```

# Events 

### `ArmorStandCreateEvent`: Triggers when a user creates an armor stand

### `ArmorStandDeleteEvent`: Triggers when a user deletes an armor stand

### `PlayerMoveArmorStandEvent`: Triggers when a user moves an armor stand

### `ArmorStandRenameEvent`: Triggers when a user renames an armor stand

### `ArmorStandStateChangeEvent`: Triggers when a user changes state of an armor stand
