## Most of the syntax is the same as the regular [KubeJS Create](https://wiki.latvian.dev/books/kubejs/page/kubejs-create) syntax, with a few exceptions.

### .recipeTier() 
- Minimum tier a machine must be to perform the recipe.

- Accepts a number, ``0-9`` inclusive. (0 = ULV, 1 = LV, etc) 

- Defaults to ``0`` if not specified.

### .circuitNumber() 
- Circuit number that a machine must be set as to perform the recipe.

- Accepts any number between ``0`` and ``32``, inclusive. 

- If this is omitted, any circuit number will work.