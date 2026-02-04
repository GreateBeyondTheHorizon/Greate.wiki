# Adding Tiered Splashing Recipes through KubeJS
### Syntax: `splashing(output[], input)`
```
 ServerEvents.recipes(event => {
    event.recipes.greate.splashing("minecraft:apple", ["minecraft:stone", Fluid.of('gtceu:phosphoric_acid', 100)]).circuitNumber(30).recipeTier(3)
})
    
```

* .recipeTier() is optional, will default to 0 if not specified
* .circuitNumber() is optional, will allow any circuit number to work of not specified