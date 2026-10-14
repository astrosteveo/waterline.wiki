# Ocean shader

`water/ocean.gdshader` draws the sea surface. This page records decisions about it and their reasons.

## Refraction

**Decision (issue #43, pull request #44):** what lies under the water is shifted on screen by the surface slope times the depth of water in front of it, measured along the view and capped at `refraction_max_depth` (8 m).

- The slope is the horizontal part of the world-space surface normal. It is projected through the camera, so the shift doesn't turn with the camera's heading and gets smaller with distance.
- Because the shift is proportional to the water in front of the point, it is zero at the waterline. A hull, a rider or a rock that crosses the surface stays joined where it enters the water.
- `refraction_strength` is meters of shift per meter of water per unit of horizontal normal. Real water seen from above gives about 0.25. The default is 0.5, so that ripples stay visible in shallows seen from a distance.

**Why:** the earlier version shifted by a fixed fraction of the screen (0.06 times the world normal's X and Z). A point 1 cm under the surface moved as far as the sea floor, so the underwater half of an object was drawn offset from its upper half, and the direction changed as the camera turned.

**Objects in front of the water.** With MSAA, a pixel on an object's edge has a colour that mixes the object and its background while its depth belongs to only one of them. Refracting such a pixel drew a broken, shifted outline of the craft. So the shader reads the depth at the refracted point and at four neighbours 1.5 pixels away, and limits the shift to the water in front of the nearest of them. Near an object the shift shrinks to zero gradually, instead of switching off, which used to draw hard cut lines along objects. If a thin object still lies between the pixel and the refracted point, the shader falls back to no shift for that pixel.
