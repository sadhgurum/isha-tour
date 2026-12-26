---
name: map-cross-check
description: Verify and update a modeled site map against satellite imagery, mapped features, and route classifications. Use for campus layout, roads versus pedestrian paths, buildings in context, waterways, land cover, and site boundaries.
---

# Cross-check a site map

1. Align north-up imagery with the model on two or more landmarks, and check scale, axis signs and offsets, before transferring any outline to model coordinates.
2. Pick each source for what it can establish:
   - Satellite imagery: visible roofs, vegetation, surfaces and route geometry. What lies under canopy, shadow or an overhang stays uncertain.
   - OpenStreetMap: geometry and feature tags. Read the way's access tags before calling it a footway, shared route, service road or track.
   - An official map, signs or a firsthand account: local names, boundaries and intended routes. These win over a classification inferred from a road's width.
   - If a source the user asked for is inaccessible, name the substitute you used and say the comparison is still open.
3. Work one area at a time, noting for each correction its source and what is inferred. Give visibly distinct groves, cultivation, lawns, buildings and yards separate footprints.
4. Follow both ends of every edited road, path and waterway. Model a water crossing only where there is evidence of one, and leave one visible surface where roads overlap. Pedestrian or vehicle behavior comes from the route's classification, not its list order.
5. Check the result from above and at walking height: gaps, stacked surfaces, accidental water crossings. Report what was verified visually, what in geometry, and what is approximate.

## Isha Tour

Use the campus coverage rule in `AGENTS.md`. In `src/tour.js`, map positions use metres east and north of Dhyanalinga and `geo()` converts them to scene coordinates. Update the route, land-cover, or building data that owns the feature. When changing a stream crossing, check both the rendered deck and first-person footing. For architectural details from ground-level photos, use `photo-reference-modeling`.
