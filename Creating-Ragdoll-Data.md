The ragdoll file consists of a few parts. This page will break down each section. You should know how to use JSON but it should be pretty self explanatory.

# Important
If you are trying to reference files from vanilla there is the problem of files and fields changing (such as body part names in the file) so for the main files we will be creating a mapping index for simplified names for each. Atm this only supports models and entities listed in [this](https://github.com/sekwah41/SekC-Physics/blob/master/src/main/java/com/sekwah/sekcphysics/ragdoll/generation/runtime/VanillaModelMapping.java) file(change branch for forge when supported). If you need to use a vanilla model you are free to copy any data from the minecraft.json inside SekCPhysics if I don't have it all mapped by then.

# Ragdoll Data
## Main file
```JSON
{
  "com.sekwah.spookymod.entity.Herobrine": {
    ...
  },
  "com.sekwah.bathtime.entity.RubberDuck": {
    ...
  }
}
```
The entityPackage can be just used for a placeholder for others to inherit if needed. For example in [minecraft.json](https://github.com/sekwah41/SekC-Physics/blob/master/src/main/resources/assets/sekcphysics/ragdolldata/minecraft.json) EntityBiped sets up the main biped ragdoll for the others to use but is not actually used itsself (As no entity would die that is able to trigger it)

If you are adding data for an entity though you will have to supply the full package and class name for the entity e.g. `com.sekwah.modid.entity.BigScaryMonster` would go where entityPackage is. This causes on the client side the entity to invalidate isself so the death rotation animation is not played, however items will still drop and it will be alive server side until it dies a few ticks later.

## Ragdoll JSON
```JSON
"com.sekwah.modid.entity.BigScaryMonster": {
    ...
  }
```