# Create
```
Default: true
permission: xpstorage.create.*
```

Overarching permission for the create permissions allowing players to create specific types of signs.

Children: 
  - xpstorage.create.localplayer
  - xpstorage.create.enderplayer
  - xpstorage.create.localgroup
  - xpstorage.create.endergroup


# Create new group
```
Default: true
permission: xpstorage.createnewgroup
```

Allows players to create groups for ender group signs
# Open gui others
```
default: op
permission: xpstorage.openguiothers
```

Makes people with this permission able to open GUI of other. This can be used for moderators to add or remove experience from the sign via the GUI or add/remove people from the group list of group signs.
# Change owner
```
default: op
permission: xpstorage.changeowner
```

Makes a option in the settings available to change the owner of the sign. Ender player signs stored xp will change to the new owner.

For group signs this is also available for on op's to change the owner to a player in the group list.
# Show UUID
```
default: op
permission: xpstorage.showuuid
```

Shows the UUID of the owner (and the group if available) at the owner skull in the top right;
# XPReloadGui
Permission for the command [\xpreloadgui](Commands#xpreloadgui)
```
default: op
permission: xpstorage.xpreloadgui
```

# XPStorage
Permission for the command [\xpstorage](Commands#xpstorage)
```
default: true
permission: xpstorage.xpstorage
```
