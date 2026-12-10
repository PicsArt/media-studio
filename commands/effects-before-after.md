---
description: "Show a before and an after, with a line sliding across"
argument-hint: "[your video, and the before if you have one]"
---

Load the `edit-footage` skill first and run its use case, starting from this preset: a before and an after, with a line sliding across from one to the other. The effect is added to the user's video, kept whole, as the effects job says; a reel or any editing asked for too is a cut, with the effect added at its build. Built from the `scene://before-after-wipe` template: the user's own before when they give one, otherwise a `duotone` of the same footage, never the same frames on both sides. A before video is used only in the wipe, never cut into the video.

Anything the user says below wins over the preset. Ask only for what is still missing.

The user's request: $ARGUMENTS
