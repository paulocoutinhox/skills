# Blender scripting

This reference covers building models in Blender from a Python script without opening its window, exporting them to glTF 2.0 and checking the files. The code below is documentation to adapt inside the project. Keep the project's own script next to its assets and run it with the Blender that the project names.

## Run Blender without a window

Blender runs a script in the background with these command line options:

| Option | Meaning |
| --- | --- |
| `-b` or `--background` | Run without the window. |
| `--factory-startup` | Ignore the user's startup file and preferences, so every machine builds the same result. |
| `-P <file>` or `--python <file>` | Run a Python script file. |
| `--python-exit-code <code>` | Exit with this code when a Python exception is raised, so a failed build fails the command. |
| `--` | End Blender's options. Everything after it reaches the script in `sys.argv`. |

```bash
blender -b --factory-startup --python-exit-code 1 -P tools/build-rock.py -- content/models/rock.glb
```

Check the Blender version with `blender --version` before you write the script, and read the Python API pages of that version. The bundled Python of Blender runs the script, so it can import `bpy`, `bmesh` and `mathutils` but not the project's own packages unless the script adds them on purpose.

Start every script from an empty scene, set metric units with a scale of 1.0, and make every random choice come from a seeded generator, so the same script always writes the same file.

## Build a rock that stays closed

This script builds a rock from the convex hull of random points on a squashed sphere, so the mesh is closed and every face points out. It merges near-flat triangles into facets, puts the pivot at the base, smooths by angle, bevels lightly with hardened normals, checks the mesh and exports a GLB file. Blender's up axis is Z, and the exporter turns it into the +Y up of glTF.

```python
import math
import random
import sys
from pathlib import Path

import bmesh
import bpy
from mathutils import Vector


class RockBuilder:
    @staticmethod
    def main() -> None:
        arguments = sys.argv[sys.argv.index("--") + 1 :] if "--" in sys.argv else []
        output = Path(arguments[0]) if arguments else Path("rock.glb")

        bpy.ops.wm.read_factory_settings(use_empty=True)
        bpy.context.scene.unit_settings.system = "METRIC"
        bpy.context.scene.unit_settings.scale_length = 1.0

        rock = RockBuilder.build(name="rock", seed=7, size=Vector((1.2, 0.9, 0.7)))
        RockBuilder.paint(rock, color=(0.42, 0.40, 0.37, 1.0), roughness=0.85)
        RockBuilder.check(rock)

        bpy.ops.export_scene.gltf(filepath=str(output), export_format="GLB", export_apply=True, export_yup=True)

    @staticmethod
    def build(name: str, seed: int, size: Vector) -> bpy.types.Object:
        generator = random.Random(seed)
        surface = bmesh.new()

        for _ in range(48):
            direction = Vector((generator.gauss(0, 1), generator.gauss(0, 1), generator.gauss(0, 1))).normalized()
            radius = generator.uniform(0.85, 1.0) * 0.5
            surface.verts.new(Vector((direction.x * size.x, direction.y * size.y, direction.z * size.z)) * radius)

        hull = bmesh.ops.convex_hull(surface, input=list(surface.verts))
        leftovers = {element for element in hull["geom_interior"] + hull["geom_unused"] if isinstance(element, bmesh.types.BMVert)}
        bmesh.ops.delete(surface, geom=list(leftovers), context="VERTS")
        bmesh.ops.dissolve_limit(surface, angle_limit=math.radians(10), verts=list(surface.verts), edges=list(surface.edges))

        lowest = min(vertex.co.z for vertex in surface.verts)
        bmesh.ops.translate(surface, vec=Vector((0, 0, -lowest)), verts=list(surface.verts))
        bmesh.ops.recalc_face_normals(surface, faces=list(surface.faces))

        mesh = bpy.data.meshes.new(name)
        surface.to_mesh(mesh)
        surface.free()
        mesh.shade_smooth()
        mesh.set_sharp_from_angle(angle=math.radians(30))

        rock = bpy.data.objects.new(name, mesh)
        bpy.context.collection.objects.link(rock)

        bevel = rock.modifiers.new(name="Bevel", type="BEVEL")
        bevel.width = 0.015
        bevel.segments = 2
        bevel.limit_method = "ANGLE"
        bevel.harden_normals = True
        return rock

    @staticmethod
    def paint(target: bpy.types.Object, color: tuple, roughness: float) -> None:
        material = bpy.data.materials.new(target.name)
        shader = material.node_tree.nodes.get("Principled BSDF")

        if shader is None:
            raise RuntimeError(f"The material of {target.name} has no Principled BSDF node.")

        shader.inputs["Base Color"].default_value = color
        shader.inputs["Metallic"].default_value = 0.0
        shader.inputs["Roughness"].default_value = roughness
        target.data.materials.append(material)

    @staticmethod
    def check(target: bpy.types.Object) -> None:
        surface = bmesh.new()
        surface.from_mesh(target.data)
        open_edges = [edge for edge in surface.edges if not edge.is_manifold]
        flipped_edges = [edge for edge in surface.edges if edge.is_manifold and not edge.is_contiguous]
        lowest = min(vertex.co.z for vertex in surface.verts)
        surface.free()

        if open_edges or flipped_edges:
            raise RuntimeError(f"The mesh {target.name} has {len(open_edges)} open edges and {len(flipped_edges)} edges between faces of opposite winding.")

        if abs(lowest) > 1e-5:
            raise RuntimeError(f"The pivot of {target.name} is {lowest:.4f} m away from its base.")


if __name__ == "__main__":
    RockBuilder.main()
```

The check raises an error instead of printing a warning, so `--python-exit-code 1` turns a broken mesh into a failed command. Keep the same checks for every model the project builds.

## Model shapes that people recognize

Build curved and organic shapes from curves, profiles and loops instead of stacked primitives.

- A hook, a handle or a pipe is a curve with a round bevel, converted to a mesh. Taper its radius along the curve where the real object tapers.
- A bottle, a vase or a column is a profile turned around an axis with the Screw modifier or `bmesh.ops.spin`.
- A head starts from a low cube or sphere, gets loops around the eyes and the mouth, and then gets a Subdivision Surface modifier that you apply before you add shape keys.
- Machines and buildings are boxes with bevels, insets and extrusions, and each part has its own object or its own material slot.

## Morph targets and shape keys

Blender calls morph targets shape keys. The glTF exporter's Apply Modifiers option, `export_apply`, prevents exporting shape keys. So apply every modifier yourself first, then add the shape keys, then export with `export_apply=False`. Keep the exporter's Shape Keys and Shape Key Normals options on, which are on by default.

```python
bpy.context.view_layer.objects.active = head
bpy.ops.object.modifier_apply(modifier="Subdivision")
head.shape_key_add(name="Basis", from_mix=False)
smile = head.shape_key_add(name="smile", from_mix=False)

for index in mouth_corner_indices:
    smile.data[index].co += Vector((0.0, 0.004, 0.006))

bpy.ops.export_scene.gltf(filepath=str(output), export_format="GLB", export_apply=False, export_morph=True, export_morph_normal=True)
```

Move whole regions with falloff, not single vertices, or the mouth tears. A smile moves the corners up and back, lifts the cheeks a little and narrows the eyes a little. The exporter writes the shape key names into `mesh.extras.targetNames`, which most engines read as the morph target names.

## Rigs and sockets

Keep the rest pose of the armature as the bind pose, the pose the mesh was skinned in, and keep the exporter's Use Rest Position Armature option on. Name every bone that carries an item, such as `hand.R`, and add a socket for each attachment: an Empty parented to the bone, named after its use, such as `socket_hand_right`. Set the socket's world transform where the item belongs in the rest pose, then parent it, then set the world transform again, so Blender computes the local offset:

```python
socket = bpy.data.objects.new("socket_hand_right", None)
bpy.context.collection.objects.link(socket)
placement = armature.matrix_world @ armature.data.bones["hand.R"].matrix_local
socket.parent = armature
socket.parent_type = "BONE"
socket.parent_bone = "hand.R"
socket.matrix_world = placement
```

In Blender, a bone's local Y axis runs from its head to its tail. Turn the socket, not the item mesh, so the item's own axes match the convention the engine attaches with, such as the item's up axis along the socket's up axis. The exporter writes the socket as a child node of the joint, which the engine finds by name.

## Export settings

| Setting | Value | Why |
| --- | --- | --- |
| `export_format` | `"GLB"` | One binary file with its buffers and images. |
| `export_yup` | `True` | Writes the +Y up of glTF. |
| `export_apply` | `True` without shape keys, `False` with them | Applies modifiers, but drops shape keys. |
| `export_normals` | `True` | Writes the split normals. Without them a client computes flat normals. |
| `export_tangents` | `True` when a normal map is used | Writes tangents for normal maps. |
| `export_morph`, `export_morph_normal` | `True` | Writes morph targets with their normals. |
| `export_skins` | `True` | Writes skins and joints. |
| `export_rest_position_armature` | `True` | Uses the rest pose as the bind pose. |
| `export_animation_mode` | `"ACTIONS"` | Writes each action as its own animation clip. |
| `export_lights`, `export_cameras` | `False` for models | Scenes light and frame models themselves. |
| `use_selection` | `True` when one file holds one model | Leaves helpers out of the file. |

The exporter turns quads and n-gons into triangles. It supports metallic-roughness materials from the Principled BSDF node and unlit materials through `KHR_materials_unlit`. Backface Culling on the material decides whether the glTF material is single-sided, and double-sided materials hide inverted faces instead of fixing them, so keep solid objects single-sided.

## A glTF file to compare with

A minimal glTF document shows the parts that matter for review: a node at a real position, a mesh with named morph targets, a material with metallic-roughness values and a socket node under the part that carries it.

```json
{
  "asset": { "version": "2.0" },
  "scene": 0,
  "scenes": [{ "nodes": [0] }],
  "nodes": [
    { "name": "crane", "children": [1] },
    { "name": "hook_block", "translation": [0.0, 8.0, 12.0], "children": [2] },
    { "name": "socket_hook", "translation": [0.0, -0.45, 0.0], "rotation": [0.0, 0.0, 0.0, 1.0] }
  ],
  "materials": [
    { "name": "crate_wood", "pbrMetallicRoughness": { "baseColorFactor": [0.55, 0.36, 0.2, 1.0], "metallicFactor": 0.0, "roughnessFactor": 0.8 } }
  ],
  "meshes": [
    { "name": "face", "extras": { "targetNames": ["smile", "blink"] }, "weights": [0.0, 0.0], "primitives": [{ "attributes": { "POSITION": 0, "NORMAL": 1 }, "targets": [{ "POSITION": 2, "NORMAL": 3 }, { "POSITION": 4, "NORMAL": 5 }], "material": 0 }] }
  ]
}
```

The real file also carries the accessors and buffers that this excerpt leaves out. Read the exported file as JSON, or use `gltf-transform inspect` when the project has it, to check names, node parents, material values and morph target names.

## Validate every file

Run the Khronos glTF Validator on every exported file. Its command line tool writes a JSON report next to the file and returns a nonzero exit code when it finds an error. The same validator runs in the browser and as an npm package.

```bash
gltf_validator -m content/models/rock.glb
gltf_validator -o content/models/rock.glb
```

The first command prints the messages of errors. The second prints the whole report to the terminal. Treat every error as a failure, and read every warning: a warning about a non-unit normal or an unused object often points to a real modeling mistake. Then load the file in the engine and capture it under the scene's light, because a valid file can still be badly shaped.

## Script checklist

- [ ] The script starts from an empty scene with metric units and a fixed random seed.
- [ ] Every mesh passes the closed-mesh, winding and pivot checks, and a failure stops the command.
- [ ] Modifiers are applied before shape keys, and shape keys export with their normals.
- [ ] Sockets are Empties under named bones, turned so the item's axes match the engine's convention.
- [ ] Every exported file passes the glTF Validator without errors.
- [ ] The file loads in the engine and its captures pass the review.
