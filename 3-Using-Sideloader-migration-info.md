Sideloader mods support the ability to load cards saved with older versions of mods in cases where the mod author made a mistake and changed the GUID of the mod or ID of an item, or in cases where a newer mod supersedes another mod made by a different mod author. To use the migration feature, the manifest.xml of the mod can be modified in the following ways.

### Migrate
Specify the category of the item being migrated, the old GUID, old ID, and new ID. New GUID is the GUID as specified in the manifest.xml, however you can also specify it manually if necessary.

```xml
<migrationInfo>
  <info category="ao_head" guidOld="old.guid" idOld="498" idNew="001" />
</migrationInfo>
```

`category` - The category of the item.

`guidOld` - GUID of the mod to migrate data from. May be the same as the new GUID if only the ID is changing.

`idOld` - ID of the item bring migrated.

`guidNew` - Optional. GUID of the mod to migrate data to. If not specified, uses the GUID of the manifest.xml.

`idNew` - ID to migrate to.

### Migrate All
In cases where the mod's GUID changed but all item IDs stayed the same you Migrate All can be used.

```xml
<migrationInfo>
  <info migrationType="MigrateAll" guidOld="old.guid" />
</migrationInfo>
```

`migrationType` - Type of migration to be performed. In this case "MigrateAll".

`guidOld` - GUID of the mod to migrate data from.

### Strip All
Removes all data from cards for items loaded with the specified GUID. For cases where a mod is completely obsolete and replaced by nothing or replaced by a plugin.

```xml
<migrationInfo>
  <info migrationType="StripAll" guidOld="old.guid" />
</migrationInfo>
```

`migrationType` - Type of migration to be performed. In this case "StripAll".

`guidOld` - GUID of the mod to strip data from.