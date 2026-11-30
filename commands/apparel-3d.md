---
description: Turn a garment design into a production-ready 3D model with Northlit — true to the artwork, or clean with recolourable pieces for a configurator
argument-hint: <a garment sheet or views — a file, an image URL, or a card on a canvas>
---

Make a production 3D garment with Northlit:

$ARGUMENTS

Read `get_skill` with name `apparel-3d` first and follow it — it carries every step, the checks, the files you'll need and the limits. This needs Blender on this machine (`blender --version`; on macOS it is usually `/Applications/Blender.app/Contents/MacOS/Blender`). If it isn't installed, say so and stop before any billable step.

Before generating, ask which finish they want (skip if they already said): *true to the image* — keeps folds, wrinkles and printed detail — or *clean for a configurator* — a smoothed rebuild with separate recolourable pieces and flat pattern UVs for graphics; folds and printed artwork are not carried over.

Put the finished model on the canvas with `create_scene` (`fromGlbUrl`, `runId`). Say what the renders and UV image show and which limits apply — a clean script run is not a correct model.
