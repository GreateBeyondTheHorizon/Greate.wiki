# Adding Tiered Milling Recipes through KubeJS
### Syntax: ``event.recipes.greate.milling(output[], input)``

	ServerEvents.recipes(event => {
	        //Single Items
	        event.recipes.greate.milling('diamond', 'dirt').recipeTier(4)
	        event.recipes.greate.milling(TieredOutputItem.of('diamond').withChance(0.9), 'dirt')
	
	        //Item Tags
	        event.recipes.greate.milling('diamond', '#forge:cobblestone').recipeTier(4)
	        event.recipes.greate.milling(TieredOutputItem.of('diamond').withChance(0.9), '#forge:cobblestone')
	})

***

# Adding Tiered Milling Recipes through JSON Files
## Single Items

    {
      "type": "greate:milling",
      "recipeTier": 3,
      "ingredients": [
        {
          "item": "minecraft:apple"
        }
      ],
      "results": [
        {
          "item": "minecraft:diamond"
        },
        {
          "chance": 0.25,
          "item": "minecraft:stone"
        },
        {
          "chance": 0.95,
          "item": "minecraft:emerald"
        }
      ]
    }

## Item Tags
    {
      "type": "greate:milling",
      "recipeTier": 3,
      "ingredients": [
        {
          "tag": "forge:cobblestone"
        }
      ],
      "results": [
        {
          "item": "minecraft:diamond"
        },
        {
          "chance": 0.25,
          "item": "minecraft:stone"
        },
        {
          "chance": 0.95,
          "item": "minecraft:emerald"
        }
      ]
    }