# Adding Tiered Pressing Recipes through KubeJS
### Syntax: ``event.recipes.greate.pressing(output[], input)``

	ServerEvents.recipes(event => {
	        //Single Items
	        event.recipes.greate.pressing('diamond', 'dirt').recipeTier(4)
	        event.recipes.greate.pressing('diamond', 'dirt').circuitNumber(16)
	        event.recipes.greate.pressing(TieredOutputItem.of('diamond').withChance(0.9).withExtraTierChance(0.1), 'dirt')
	
	        //Item Tags
	        event.recipes.greate.pressing('diamond', '#forge:cobblestone').recipeTier('4)
	        event.recipes.greate.pressing('diamond', '#forge:cobblestone').circuitNumber(16)
	        event.recipes.greate.pressing(TieredOutputItem.of('diamond').withChance(0.9).withExtraTierChance(0.1), '#forge:cobblestone')
	})

***

# Adding Tiered Pressing Recipes through JSON Files
## Single Items

    {
      "type": "greate:pressing",
      "recipeTier": 3,
      "circuitNumber": 16,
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
          "extraTierChance": 0.05,
          "item": "minecraft:emerald"
        }
      ]
    }

## Item Tags
    {
      "type": "greate:pressing",
      "recipeTier": 3,
      "circuitNumber": 16,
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
          "extraTierChance": 0.05,
          "item": "minecraft:emerald"
        }
      ]
    }