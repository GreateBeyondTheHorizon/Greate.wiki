### type
- Recipe type (crushing, milling, pressing, etc.)

### recipeTier
- Minimum tier a machine must be to perform the recipe.

- Accepts a number, ``0-9`` inclusive. (0 = ULV, 1 = LV, etc)

- Defaults to ``0`` if not specified.

### circuitNumber
- Circuit number that a machine must be set as to perform the recipe.

- Accepts any number between ``0`` and ``32``, inclusive. 

- If this is omitted, any circuit number will work.

### ingredients
- JSON Array of input as a JSON Object.
- Can be a single item, or an item tag.

### processingTime
- Time (in ticks) to perform a recipe.

### results
- JSON Array of outputs as separate JSON Objects.

### extraTierChance
- Adds a bonus to chance outputs depending on the tier of machine and tier of recipe.

- Must be used in combination with ``chance``.

- Formula: ``extraTierChance`` * (``machineTier`` - ``recipeTier``)

- Example: 
    - chance: 0.5
    - extraTierChance: 0.1
    - machineTier: high
    - recipeTier: low
    - 0.1 * (3 - 1) = 0.2 will be added to ``chance`` for the specified chance output.

- Accepts any number between ``0.0`` and ``1.0``, inclusive.

- If this is omitted, no extra bonus will be applied to chance outputs.