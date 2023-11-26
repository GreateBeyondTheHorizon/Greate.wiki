# Adding Tiered Pressing Recipes through KubeJS
### Syntax: ``event.recipes.greate.pressing(output[], input)``

    ServerEvents.recipes(event => {
            event.recipes.greate.pressing('diamond', 'dirt').recipeTier('extreme')
            event.recipes.greate.pressing('diamond', 'dirt').circuitNumber(16)
            event.recipes.greate.pressing('diamond', 'dirt').withChance(0.9).withExtraTierChance(0.1)
    })

***

# Adding Tiered Pressing Recipes through JSON Files
    {
      "type": "greate:crushing",
      "recipeTier": "high",
      "ingredients": [
        {
          "item": "minecraft:apple"
        }
      ],
      "processingTime": 250,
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
          "item": "minecraft:cobblestone"
        }
      ]
    }