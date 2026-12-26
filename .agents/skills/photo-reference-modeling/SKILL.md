---
name: photo-reference-modeling
description: Refine a real building, shrine, gate, monument, or site feature in a 3D model using user photos and online visual references. Use for architectural form, facade and roof details, materials, entrances, and interiors.
---

# Model architectural detail from photos

1. Identify the exact place, checking aliases, spellings and nearby lookalikes, and the dates of photos, so different buildings or construction phases stay distinct.
2. Start from the user's photos and corrections, then search for official or attributable photos of the missing angles: a front or three-quarter view plus a side, rear, aerial or interior one.
3. Take the footprint and orientation from aerial or mapped outlines, and proportions from ground photos, measured against repeated elements such as doorways, bays or steps.
4. Build the silhouette, roofline, symmetry and entrances first, then the details visible at the scale they will be seen. Leave hidden or conflicting features simplified. Photos are reference only, unless reuse of the asset is licensed.
5. Compare the model from the reference angles and from the visitor's view, including door and stair clearance and any cutaway mode. Report what the references support and what is an estimate.

## Isha Tour

Find the landmark in `COMPONENTS` in `src/tour.js` and inspect its factory, camera presets, visitor clearance, and roof cutaway behavior. Factories normally model the building front along local +Z, while the component sets its world position and rotation. Keep detail in the existing factory unless a separate view or component serves the request. For site placement, roads, or land cover, use `map-cross-check`.
