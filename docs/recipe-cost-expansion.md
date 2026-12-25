# Space Engineers 2: fully expanded block material costs

## Question and short answer

When a welder is aimed at a block, the UI can show the block's component requirements and a materials/raw-recipe view. Do not assume that the latter is a fully expanded list of gatherable resources: if a required component is made separately, its own production recipe may still be a separate step.

At the time of writing, this project has not verified that the game provides a built-in, recursively expanded "100% raw materials" view for a selected block. Treat the UI's raw/materials view as an in-game recipe view, not as proof that every intermediate component has been expanded. Verify any UI interpretation against the current game build before relying on it.

A complete base-material bill can be calculated accurately by recursively expanding the block's component requirements through each component's production recipe, then combining quantities. It is relatively cheap if the current game build exposes authoritative recipe definitions through a supported API or data format. If it does not, carefully transcribing the relevant UI recipes into a small table is a low-cost fallback; it is more work and easier to get out of date.

## What "100% raw" should mean

Define the endpoint before calculating:

- **Terminal crafting inputs:** items with no further production recipe in the selected recipe set.
- **Ore-level inputs:** mined resources, which may require expanding ingot/refining steps as well as component crafting.

These are different totals. A bill that stops at ingots is complete for component production but is not an ore-level bill if those ingots must be refined from ore. The total is also a production requirement, not an inventory-adjusted shopping list; subtracting owned materials should be a separate step.

## Cheap, accurate calculation

Represent a block as requirements for components, and each component recipe as input quantities plus output quantity. Then:

1. Read the selected block's required component quantities.
2. Group identical component types and add their required quantities.
3. For each component, find its actual production recipe. If there are multiple recipes, record which one is selected; do not silently assume they are interchangeable.
4. Expand the recipe's inputs the same way, until each remaining item is an explicitly chosen terminal material.
5. Aggregate equal terminal materials across all branches.
6. Preserve recipe batch sizes and output quantities. For an executable crafting plan, use enough whole batches to meet each aggregated requirement; also report an unrounded theoretical total only if useful.
7. If an ore-level total is wanted, continue through refining/conversion recipes and include their yields.

A spreadsheet is sufficient for a small number of blocks. A small local calculator becomes worthwhile for many blocks: store recipes as `output item + output quantity + input item/quantity pairs`, recursively expand requirements, and aggregate by stable item identifier. Flag missing recipes, multiple recipe choices, cycles, and non-craftable inputs instead of treating them as zero-cost. Keep a separate view of (a) theoretical proportional material totals and (b) whole-batch production requirements, because rounding each intermediate recipe can change the final totals.

## Data-source preference and validation

For a plugin implementation, first determine whether the installed game build exposes recipe/product definitions through a documented, supported API. If it does, read those definitions and the block's component requirements at runtime and keep the calculation on plain data where possible. If no supported data source is available, use manually captured in-game recipes as a provisional dataset and label it with the game version/date. Compare calculated results with the UI for a simple block and at least one block that uses a separately manufactured component; check every recipe output quantity and batch rounding.

Do not infer recipe completeness from a label alone, and do not hard-code observed values as universal: recipes can change between game versions or differ by selected production path. This project also reserves direct game API access for `Game\`; see the [project layout and game-code boundary](../README.md#project-layout). Keep restricted game code or decompilations out of external services.

## Future exploration checklist

- [ ] In the current game build, record the exact labels and contents of both welder/block recipe views.
- [ ] Check whether a UI action or supported API exposes recursive expansion, and whether it stops at components, ingots, or another layer.
- [ ] Identify the authoritative supported source for block component counts and component production recipes.
- [ ] Confirm recipe identifiers, output quantities, alternatives, byproducts, and whether production is batch-rounded.
- [ ] Decide whether the requested endpoint is terminal crafting inputs, ingots, or mined ores.
- [ ] Prototype the recursive aggregation with one known block; compare the result against manually expanded recipes.
- [ ] Record the tested game version and refresh the dataset/calculation when recipes change.

## Current status

This note records a practical method and the unresolved verification questions; it does not claim that a recursive-cost API or built-in 100% raw-material view has already been found. The next useful step is an in-game check plus a supported-API/data-source check for the current build.
