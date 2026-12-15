# Custom environment generation

The user may request **any** setting. Do not treat the built-in world list as the limit. Built-in worlds are reusable starting points; when one is not a close visual match, create a dedicated procedural Three.js environment.

## How the story selects a custom environment

1. Turn the requested environment into a short lowercase slug, for example `royal-kingdom`, `haunted-school`, `tropical-island`, or `underwater-city`.
2. Create `custom/<slug>.js` in the workspace's `custom/` folder.
3. Export a place module with `kind: 'place'` and a `build({ T, seed, rng, theme, box, mat })` function that returns a Three.js `Group`.
4. In `story.json`, set the matching place to `"build": "world:<slug>"`.
5. Run `node plan-scene.mjs <scene> --force`, then `node render.mjs world` and `node render.mjs stills`. Inspect the result and improve the environment before the final render.

The loader contract is:

```js
export default {
  kind: 'place',
  sky: ['#3b5d91', '#d8b9a0'], // optional: sky top and horizon colours
  theme: 'sunny',              // optional: a CITY_THEMES name
  build({ T, seed, rng, theme, box, mat }) {
    const root = new T.Group()
    // Add terrain, architecture, landmarks, trees, props and distant silhouettes.
    // box(root, width, height, depth, color, x, y, z) creates a shadow-casting box.
    return root
  },
}
```

`box(parent, width, height, depth, color, x, y, z)` and `mat(color)` are provided. Use `T` for Three.js geometry/materials and `rng` for repeatable variation. The engine adds lighting, fog and a sky unless the module overrides the sky/theme. Do not access browser globals, network services, or external model-generation services from the module.

## Environment quality requirements

- Build the whole location, not a tiny set: foreground staging area, ground/terrain, midground structures, distant skyline/treeline/mountains, and recognisable landmarks.
- Match the requested place literally. A kingdom needs castle walls/towers, a large arena, gates, banners and surrounding buildings; a school needs a campus, multiple buildings, playground/courtyard and school details; a forest needs dense layered trees, paths, rocks and depth; an island needs shoreline, ocean, beach, palms and island interior.
- Keep the central acting zone around the origin clear enough for the characters and camera. Put tall landmarks behind or to the sides so they do not hide dialogue or fights.
- Make the environment large enough for the requested scene and number of characters. For a crowd or battle, leave a broad flat arena/plaza and arrange set dressing around its perimeter.
- Use varied shapes, materials and colours. Avoid a single flat floor with a few repeated boxes.
- Keep the environment deterministic from `seed` so the same scene stays consistent between stills and video frames.
- If the user asks for a named fictional setting, create an original visual interpretation rather than pretending a built-in world is an exact match.

## Built-in worlds

The current built-in outdoor kinds include: `city`, `downtown`, `oldtown`, `market`, `suburb`, `meadow`, `plaza`, `forest`, `hills`, `beach`, `sports`, `park`, `campus`, and `space`. Rooms include: `living`, `classroom`, `diner`, `library`, `bedroom`, `kitchen`, `hallway`, `cafeteria`, `bathroom`, and `office`.

Use `world:<kind>` or a suitable `room:<kind>` when it matches. For a custom environment, use the `custom/<slug>.js` workflow above; never silently fall back to `room:living`.

## Character count: 1–100

- `story.json` supports up to 100 named entries in `cast`.
- Every cast entry must have a unique `name` and a valid `preset` or a custom `look`.
- To create a crowd of a chosen size, generate that many cast entries with unique names and varied seeds/outfits. Example: `warrior-01` through `warrior-50`, each with `preset: "knight"` and a distinct seed.
- Keep named speaking/fighting roles in the foreground. Put the rest in organised rows, ranks or tiers. Do not place 100 characters shoulder-to-shoulder in one line; leave collision-safe gaps and use depth rows.
- For performance, only direct the crowd members who should be visible in the current shot. A 100-character scene is supported but will take longer to plan and render than a small cast.
