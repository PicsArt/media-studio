# A 2D film camera: pan, push-in, parallax

A pan is a moving parent, a push-in is `camera.zoom`, parallax is depth. With the pivot left at the
centre, the focus stays centred through the zoom and nothing drifts.

1. **Pan.** Put the scenery and the actors under one empty layer, `world`
   (`content: {"kind": "empty"}`), and key its `position` to `[W/2 - focusX, H/2 - focusY]`, where
   `focus` is the composition-space point that should sit at the centre. Key `camera.position` never.
2. **Push-in.** Key `composition.camera.zoom` about the default centre pivot, on the **same times and
   easing** as the pan keys, so the focus stays centred.
3. **Parallax.** A background layer is a child of `world` at `transform.z = -D` with `D = W * 50 / 36`
   (the default `camera.distance`). At that depth it projects at half size and the pan moves it half
   as far; restore its size with `scale [2, 2]` and `anchor [0, 0]` and set `position` to `[-W/2, -H/2]`
   so it reads as authored while the camera sits at the centre. Nearer layers stay at `z = 0` and pan
   at full speed; other depths scale as `D / (D - z)`.
4. **Sky.** A layer that must not move or scale with the camera (sky, sun, clouds) is a root layer with
   `cameraExempt: true`, outside `world`.

The pan is an empty parent moved against the subject (the After Effects null); the push-in is
`camera.zoom` (the `push_in` preset does it). A rig under `world` cannot walk forward: a walk that
travels needs a layer with no parent, and the walk presets refuse one under a parent. To follow a
walker, take it out of `world` as a root layer, walk it in place (`travel: "in_place"`) and apply
`ground_scroll` to `world` with the same walk numbers, so the set moves with the steps and the walker's
planted foot stays put (character-rigging's `rig-act` reference, when it is among your skills). Never leave the walker under the
parent that scrolls: it would ride with the ground and its feet would slide. Never settle a walk by
hand afterwards: a second writer on the same tracks is what pops at the stop.

Verify with `picsart_scene_query_layout` at two times: near layers move by the pan, the background
layer by half.


**A character in a picture place.** Stand it on the place's floor with `motionPreset:on_floor` and check it with `picsart_scene_lint_layout`
`on_floor`: see cut-from-one-picture in character-rigging, when it is among your skills.

Draw a mid-band object to end below the floor's top edge: the ground band paints over the mid band,
so an object ending on the floor line shows its base sliding against the floor as the camera pans.

Check each shot in `picsart_scene_lint_layout`: `{"kind": "bleed", "members": [{"id": "far"}, ...]}` holds every
plate past the frame edges it bleeds at the first sample (four edges: it covers the frame) at every
sample, so no band shows a cut edge; and `{"kind": "order", "axis": "paint", "members": [front piece,
character, ground]}` holds the paint stack front to back (on `axis: "depth"` a character and the ground
tie at `z = 0` and the check succeeds whichever paints first). Scenery drawn past the frame is listed neither as
mostly off canvas nor in `edgeCut`; the front piece's overlap with the ground stays a collision marked
`depthStacked`, intended.
