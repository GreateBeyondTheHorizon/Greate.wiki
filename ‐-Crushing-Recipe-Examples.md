# Adding Tiered Crushing Recipes through KubeJS
### Syntax: ``event.recipes.greate.crushing(output[], input)``

    ServerEvents.recipes(event => {
            //Single Items
            event.recipes.greate.crushing('diamond', 'dirt').recipeTier('extreme')
            event.recipes.greate.crushing('diamond', 'dirt').processingTime(200)
            event.recipes.greate.crushing(TieredOutputItem.of('diamond').withChance(0.9).withExtraTierChance(0.1), 'dirt')

            //Item Tags
            event.recipes.greate.crushing('diamond', '#forge:cobblestone').recipeTier('extreme')
            event.recipes.greate.crushing('diamond', '#forge:cobblestone').processingTime(200)
            event.recipes.greate.crushing(TieredOutputItem.of('diamond').withChance(0.9).withExtraTierChance(0.1), '#forge:cobblestone')
    })

***

# Adding Tiered Crushing Recipes through JSON Files
## Single Items

    {
      "type": "greate:crushing",
      "recipeTier": "high",
      "processingTime": 200,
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
      "type": "greate:crushing",
      "recipeTier": "high",
      "processingTime": 200,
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