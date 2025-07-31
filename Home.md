## This wiki will discuss how to add recipes to Greate, either using JSON files or through KubeJS.

If using KubeJS:
- The [KubeJS](https://wiki.latvian.dev/books/kubejs) and [KubeJS Create](https://wiki.latvian.dev/books/kubejs/page/kubejs-create) wikis will be of use.

If using Datapacks:
- The [Datapack](https://minecraft.wiki/w/Data_pack) wiki will be of use.

**Note**: If you want recipes with ingredients that have higher stack count than 1, you'll have to use [Gregtech's](https://gregtechceu.github.io/GregTech-Modern/Modpacks/Other-Topics/Adding-and-Removing-Recipes/) KubeJS syntax instead.

**Note** If you want to use KubeJS you need to install KubeJS-Create.

If you want certain inherited recipes to be ignored, add either `_manual_only` or `_electric_only` to the end of a recipe id.

- Mechanical Press will inherit from the Bender
- Mechanical Mixer will inherit from the Mixer
- Mechanical Saw will inherit from the Cutter
- Millstones/Crushing Wheels will inherit from the Macerator
- Unfortunately, this will not work with any Encased Fan recipe subtype.