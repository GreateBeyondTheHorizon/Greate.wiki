# Adding Tiered Pressing Recipes through KubeJS
### Syntax: ``event.recipes.greate.pressing(output[], input)``

    ServerEvents.recipes(event => {
            event.recipes.greate.pressing('diamond', 'dirt').recipeTier('extreme')
            event.recipes.greate.pressing('diamond', 'dirt').circuitNumber(16)
            event.recipes.greate.pressing('diamond', 'dirt').withChance(0.9).withExtraTierChance(0.1)
    })

### .recipeTier() 
- Minimum tier a machine must be to perform the recipe.

- Accepts ``ultra_low``, ``low``, ``medium``, etc. 

- Defaults to ``ultra_low`` if not specified.

### .circuitNumber() 
- Circuit number that a machine must be set as to perform the recipe.

- Accepts any number between ``0`` and ``32``, inclusive. 

- If this is omitted, any circuit number will work.

### .withExtraTierChance() 
- Adds a bonus to chance outputs depending on the tier of machine and tier of recipe.

- Must be used in combination with .withChance().

- Formula: ``baseExtraChance`` * (``machineTier`` - ``recipeTier``)

- Example: 
    - chance: 0.5
    - baseExtraChance: 0.1
    - machineTier: high
    - recipeTier: low
    - 0.1 * (3 - 1) = 0.2 will be added to ``chance`` for the specified chance output.

- Accepts any number between ``0.0`` and ``1.0``, inclusive.

- If this is omitted, no extra bonus will be applied to chance outputs.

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
          "extraTierBonusChance": 0.05,
          "item": "minecraft:cobblestone"
        }
      ]
    }