The ragdoll file consists of a few parts. This page will break down each section. You should know how to use JSON but it should be pretty self explanatory.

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