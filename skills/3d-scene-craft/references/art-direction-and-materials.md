# Art direction and materials

This reference covers the look of a scene: the style, the palette, the value structure and the materials. A style is a set of rules that every object follows, so the scene reads as one world instead of a pile of parts.

## Stylized low-poly and toon looks

A stylized look simplifies the world on purpose. It reads well at small sizes, runs on modest GPUs and hides nothing, so every shape must be deliberate.

| Rule | Low-poly | Toon |
| --- | --- | --- |
| Shapes | Big, simple forms with clear facets and chunky proportions | Smooth, rounded forms with clear silhouettes |
| Normals | Flat facets on rocks and terrain, smooth by angle on made objects | Smooth, with split normals only at real creases |
| Edges | Soft bevels so edges catch light | Outlines of one consistent width, or bevels that catch a rim |
| Shading | Plain lambert or PBR with high roughness | Two or three light bands with a sharp or narrow step between them |
| Texture | Flat color per material or per vertex, gradients at most | Flat color, with small painted details only where the eye goes |
| Detail | In the silhouette, not in surface noise | In the silhouette and the outline |

Choose one look per project and write its rules in the style guide: proportions, bevel width, outline width, number of light bands, palette, roughness range and how many details an object may carry. Every new object follows the guide. An object that breaks it, such as a photo-textured rock in a flat-colored world, pulls the eye away from the idea of the scene.

Keep detail where the viewer looks. The subject gets the finest shapes and the strongest contrast. The background gets fewer shapes, lower contrast and colors that lean toward the sky color, which is how distance looks in real air.

## A limited palette

A palette of five to eight hues plus a few neutrals keeps a scene calm and lets the important colors stand out.

- Pick a base hue for the world, such as warm green for a garden, and its light and dark steps.
- Pick one accent hue for the subject or the active state, and keep it out of the rest of the scene.
- Pick neutrals for ground, stone and metal, leaning slightly warm in sunlight and slightly cool in shade.
- Reserve two or three hues for state colors, such as idle, active and done, and give each one a legend.
- Keep saturation moderate on large areas. Strong saturation belongs to small areas that must catch the eye.

State colors must stay apart for people with color vision deficiency. Pair each color with a second cue, such as a shape, an icon, a label or a pattern, and prefer a palette designed for color vision deficiency, such as the eight colors of the Color Universal Design guidelines.

## Value contrast

Value is how light or dark a color is, apart from its hue. The eye reads value before hue, so a scene that does not read in grayscale does not read at all.

- Convert each capture to grayscale. The subject must separate from what is behind it by a clear step, light against dark or dark against light.
- Group values into three to five levels: the sky or background, the ground, the large objects and the subject. Let the subject own the strongest contrast.
- Avoid a subject whose value matches its background, such as a gray crane in front of a gray sky. Change the material, the background or the light, not only the hue.
- Keep pure white and pure black out of materials. They leave no room for light and shadow to show shape.

## PBR metallic-roughness materials

Physically based rendering (PBR) describes a surface by a few measured properties, so it looks right under any light. glTF uses the metallic-roughness model.

| Property | Meaning | Values |
| --- | --- | --- |
| Base color | The color of a non-metal, or the reflection color of a metal | sRGB color. For non-metals keep it between about 30 and 240 out of 255, so no material is pure black or pure white. |
| Metallic | Whether the surface is a metal | 0 for non-metals, 1 for metals. Values between belong only to blends, such as rust on steel or dust on gold. |
| Roughness | How blurred the reflections are | 0 is a mirror, 1 is fully matte. Painted wood 0.6 to 0.8, plastic 0.3 to 0.6, rubber 0.8 to 0.95, polished metal 0.1 to 0.3, stone 0.7 to 0.95. |
| Normal map | Small surface direction changes | Linear data, with tangents exported. |
| Occlusion | Ambient light blocked by nearby surfaces | Linear data, packed with metallic and roughness in many files. |
| Emissive | Light that the surface gives off | sRGB color with a strength. Use it for screens, lamps and highlights of the active state. |

In glTF, a non-metal reflects 4 percent of light head-on whatever its color, and a metal's base color is its reflection color. A metal with a dark base color therefore looks black under most light. Give metals bright base colors, such as about 0.95 for silver, 1.0, 0.78, 0.34 for gold and 0.95, 0.64, 0.54 for copper in linear values, and let roughness carry the difference between polished and worn.

Color textures, base color and emissive, are sRGB. Data textures, normal, metallic, roughness and occlusion, are linear. A data texture read as sRGB shades wrong and is a common cause of surfaces that look too dark or too shiny.

Stylized scenes keep the same model with simpler values: flat base colors, high roughness on most surfaces, a few metals with lower roughness for sparkle, and emissive only for the things that should glow.

## Materials checklist

- [ ] The palette has one accent hue for the subject and a legend for each state color.
- [ ] The subject separates from its background in grayscale.
- [ ] Non-metals have metallic 0, metals have metallic 1 and a bright base color.
- [ ] Roughness follows the real material, and no large surface is a mirror by accident.
- [ ] Color textures are sRGB, data textures are linear.
- [ ] Every object follows the project's style guide.
