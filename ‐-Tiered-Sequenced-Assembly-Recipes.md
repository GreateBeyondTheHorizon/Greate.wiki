# Adding Tiered Sequenced Assembly Recipes through KubeJS
### Syntax: ``event.recipes.create.sequenced_assembly(output[], input, sequence[]).transitionalItem(item).loops(int)``

    ServerEvents.recipes(event => {
	 event.recipes.createSequencedAssembly(['minecraft:diamond'], 'minecraft:apple',
		[
			event.recipes.greate.cutting('minecraft:stone', 'minecraft:stone').recipeTier(4),
			event.recipes.greate.pressing('minecraft:stone', 'minecraft:stone').recipeTier(4).circuitNumber(19)
		]
	 ).transitionalItem('minecraft:stone').loops(1)
    })

* .recipeTier() is optional, will default to 0 if not specified
* .circuitNumber() is optional, will allow any circuit number to work of not specified

***

# Adding Tiered Sequenced Assembly through JSON Files
    {
      "type": "create:sequenced_assembly",
      "ingredient": {
          "item": "minecraft:apple"
        },
      "loops": 1,
      "results": [
        {
          "chance": 8.0,
          "item": "minecraft:diamond"
        },
        {
          "chance": 2.0,
          "item": "minecraft:gold_ingot"
        }
      ],
      "sequence": [
      {
        "type": "greate:cutting",
        "recipeTier": 3,
        "ingredients": [
          {
            "item": "minecraft:stone"
          }
        ],
        "results": [
          {
            "item": "minecraft:stone"
          }
        ]
      },
      {
        "type": "greate:pressing",
        "recipeTier": 3,
        "circuitNumber": 3,
        "ingredients": [
          {
            "item": "minecraft:stone"
          }
        ],
        "results": [
          {
            "item": "minecraft:stone"
          }
        ]
      }
    ],
    "transitionalItem": {
      "item": "minecraft:stone"
      }
    }