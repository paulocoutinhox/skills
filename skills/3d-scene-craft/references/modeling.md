# Modeling

This reference covers the shape of each object: its size, its edges, its normals, its topology, its pivot and its detail at a distance. It applies to meshes built in code, meshes made in Blender and engine primitives alike.

## Scale in meters

Build every object at its real size in meters, the unit of glTF and of most physics and audio systems. A wrong size breaks light falloff, shadow bias, physics, camera near planes and the viewer's sense of the scene.

| Object | Typical size |
| --- | --- |
| Adult person | 1.6 to 1.85 m tall, shoulders about 0.45 m wide |
| Door | 2.0 to 2.1 m tall, 0.8 to 0.9 m wide |
| Table | 0.72 to 0.76 m tall |
| Chair seat | 0.43 to 0.48 m high |
| Stair step | 0.15 to 0.19 m rise, 0.25 to 0.30 m tread |
| Car | 4.0 to 4.8 m long, 1.4 to 1.6 m tall |
| Shipping crate | 1.0 to 1.2 m wide |
| Small tree | 3 to 6 m tall |
| Crane hook for a few tonnes | 0.3 to 0.6 m tall |

Stylized scenes may push proportions, such as large heads or chunky props, but keep the overall size of each object real, so light and physics behave. When the engine uses another unit, convert once at the import boundary and never inside the scene.

## Bevels on hard edges

A perfectly sharp edge catches no light, so boxes look like flat cut-outs. Bevel every hard edge that faces the camera. Use a width of about 1 to 3 percent of the object's size, such as 1 cm on a 1 m crate, with 1 segment for a chamfer or 2 to 3 segments for a rounded edge. Larger bevels read as soft and toy-like, which suits a stylized look.

In Blender, use the Bevel modifier with Limit Method set to Angle and turn on Harden Normals, which keeps the flat faces flat while the bevel faces carry the curve. Apply it before export when the object has no shape keys, or keep it in the evaluated mesh through the exporter's Apply Modifiers option. In code, bevel by building the chamfer faces yourself or by rounding the corners of the profile you extrude.

## Smooth and split normals

A normal is the direction a surface faces, which lighting reads at every pixel. Shared normals make a surface look smooth, and split normals make a crease look sharp.

- Split normals where the angle between faces is larger than about 30 degrees, and smooth them below. Blender's Smooth by Angle does this, and in code you duplicate the vertices along the crease so each side keeps its own face normal.
- Never smooth across a hard edge. Smoothing a cube's corners gives dark gradients across its faces, and smoothing a rock with sharp facets gives the dark wedges of a broken surface.
- For hard-surface models with bevels, weight normals by face area, such as Blender's Weighted Normal modifier, so large flat faces stay flat.
- Normals must have unit length. The glTF specification requires a client to compute flat normals when a primitive has none, so a model exported without normals looks faceted.
- Morph targets need their own normals, or a smiling mouth keeps the shading of the neutral mouth and looks smeared. In Blender, keep the exporter's Shape Key Normals option on.

## Closed meshes with consistent winding

A closed (manifold) mesh has every edge shared by exactly two faces, with no holes, no loose vertices and no faces inside other faces. Winding is the order of a triangle's corners, which decides which side is the front. glTF and most engines treat counter-clockwise as the front.

- Keep every solid object closed. Open meshes leak light in shadow maps and show holes from angles nobody checked.
- Make all faces point out. In Blender, use Recalculate Outside and look at the Face Orientation overlay, where blue is the front and red is the back.
- Avoid negative scale on objects. glTF uses the determinant of a node's world transform to pick the winding, so a mirrored object flips its faces. Apply the scale before export, or build the mirrored mesh with its winding reversed.
- Do not stack coplanar faces. Two faces at the same depth fight for the same pixels. Delete the hidden one or move it.
- Remove sliver triangles, which are very long and thin. They shade badly and break shadow maps. Merge vertices closer than about 0.1 mm.

For random shapes such as rocks, start from a method that is closed by design. A convex hull of random points on a squashed sphere is always closed, convex and wound the same way. Then dissolve near-flat triangles into larger facets, bevel lightly and split normals by angle. Displacing a sphere's vertices with random offsets, by contrast, folds faces over each other and leaves dark broken wedges.

## Pivots at the base

The pivot, or origin, is the point the object rotates and scales around and the point its position names. Put it where the object meets the ground: the center of the bottom of a crate, between the feet of a character, the base of a tree. Then a position with a height of 0 stands the object on the ground. Objects that hang put the pivot at the hanging point, such as the top of a hook's eye. Rotating parts, such as wheels and doors, put it on their axis or hinge.

## Levels of detail that keep the silhouette

A level of detail (LOD) is a simpler version of a mesh that replaces it at a distance. The silhouette, the outline against the background, is what the eye reads first, so keep it while you remove inner detail.

- Reduce triangles by about half per level, and switch levels when the object's screen height drops by about half.
- Keep the outline vertices, the vertices on UV seams and the vertices on hard edges. Remove vertices on flat or gently curved inner areas first.
- Compare each level with the one before it at the distance where it switches. A visible pop means the switch is too close or the silhouette changed.
- Small scenes for demos and tests rarely need levels of detail. Add them only when the scene shows many copies or large distances.

## Enough vertices where shapes deform

A shape that bends, through morph targets or bones, needs edge loops where it bends.

- A mouth needs at least three loops around the lips and loops that continue into the cheeks, so a smile moves the cheeks too. A sphere with a few rings cannot make a mouth and gives a lumpy blob.
- Eyes need loops around the lids, so blinks close cleanly.
- Elbows, knees and fingers need three loops at each joint, so the volume holds when the joint bends.
- Cables and ropes need a segment every few centimeters along the part that curves.
- Faces built for a stylized look can stay low in total count but must keep those loops. A head of about 1,000 to 3,000 triangles with proper loops looks better than 20,000 triangles of a subdivided sphere.

Test every morph target and every joint at its extreme value before you call the model done. Look for faces that cross each other, collapsed volume and stretched textures.

## Model checklist

- [ ] Size in meters matches the real object.
- [ ] Hard edges facing the camera are bevelled.
- [ ] Normals are split at hard edges and smooth on curves, with no dark wedges.
- [ ] The mesh is closed, faces point out, and no scale is negative.
- [ ] No coplanar overlaps, no slivers, no loose vertices.
- [ ] The pivot sits at the base, the hanging point or the hinge.
- [ ] Deforming areas have the loops they need, and every extreme pose looks clean.
