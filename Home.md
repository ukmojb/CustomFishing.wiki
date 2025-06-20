Welcome to the CustomFishing wiki!


The following is the general example:


## Example

```
import crafttweaker.item.IItemStack;
import crafttweaker.liquid.ILiquidStack;
import mods.customfishing.FishingBulider;
import crafttweaker.entity.IEntityLiving;
import crafttweaker.entity.IEntityLivingBase;


FishingBulider.create(<fluid:pyrotheum>, "minecraft:chests/end_city_treasure")
      .setChance(0.5F)
      .setFishBait(<minecraft:diamond>)
      .setDay(true)
      .register();

FishingBulider.create(<fluid:redstone>, "minecraft:chests/village_blacksmith")
      .setChance(0.5F)
      .setFishBait(<minecraft:diamond>)
      .setDay(true)
      .register();

FishingBulider.create(<fluid:water>, <minecraft:book>)
      .setChance(0.4F)
      .setFishBait(<minecraft:diamond>)
      .setDay(false)
      .register();

for e in game.entities {
    FishingBulider.create(<fluid:water>, e)
          .register();
}

FishingBulider.create(<fluid:lava>, <minecraft:redstone_lamp>)
      .setChance(0.8F)
      .setFishBait(<minecraft:diamond>)
      .setDay(true)
      .register();

//old method
FishingInCustomLiquid.inLiquidItemChancePoolDimBiome(<liquid:lava>, "", <minecraft:book>, 0.9F, "minecraft:plains", null);
```

