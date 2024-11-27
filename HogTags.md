# HogTags
HogTags are a rough equivalent to the modern tagging system. [Fabric Common Tags](https://fabricmc.net/wiki/community:common_tags#biome_tags) are the preferred standard, where [vanilla tags](https://minecraft.wiki/w/Tag) are used when there is no Fabric Common equivalent.

Current tag pools
- `minecraft:blocks` (blocks)
- `minecraft:items` (items)
- `minecraft:worldgen/biome` (biomes)

## Configuration
This feature cannot be toggled off via the configs. A user may add/remove tags with CraftTweaker, or via data provided in the config dir or mod jars.
`utils.cfg`, `f3 and tooltips` category:
- `hogTagsInF3`, boolean
  - Toggles the display of block and biome tag lists in F3.
- `hogTagsInItemTooltip`, boolean
  - Toggles the display of item tag lists in F3.

## Related Mixins/ASM
[`MixinOreDictionary`](https://github.com/Roadhog360/HogUtils/blob/main/src/main/java/roadhog360/hogutils/mixins/early/hogtags/MixinOreDictionary.java) > `OreDictionary.class`
 - `registerOreImpl`: Injects after `OreDictionary#getOreID` to apply auto-tagging logic from OreDictionary registration, also used in the new OreRegisterEventPre to allow canceling the registration of OreDictionary tags.

## Usage
When blocks or items are tagged, you may either tag a specific metadata, or `OreDictionary.WILDCARD_VALUE` which will apply the tag to any meta called for the block.

### Adding/Removing tags via code
The base functions for adding tags to/from objects can be found in [HogTags.java](https://github.com/Roadhog360/HogUtils/blob/main/src/main/java/roadhog360/hogutils/api/hogtags/HogTags.java). However, these should only really be used if you are adding your own custom tag container. For adding tags to the existing tag containers, see [HogTagsHelper.java](https://github.com/Roadhog360/HogUtils/blob/main/src/main/java/roadhog360/hogutils/api/hogtags/HogTagsHelper.java).

### Adding/Removing tags via CraftTweaker
[NOT IMPLEMENTED YET]

### Adding/Removing tags via tag json files
[NOT IMPLEMENTED YET]