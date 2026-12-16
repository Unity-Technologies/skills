---
name: edit-terrain
description: "Edits Unity terrain: sculpts heights, paints layers, places trees and grass, cuts holes and changes settings. Make sure to use this skill when the user shapes, paints or populates a Terrain. Not for terrain shaders or performance."
---

Changes Terrain tiles in the open Editor: heights, texture layers, trees, grass and other details, holes, neighbor tiles
and terrain settings.

## Important

- Use the unity cli (`unity command --format json`) and the `unity-cli` and `unity-pipeline` skills for each step.
- Run C# with `unity command script eval --code '<snippet>'`. `return` what you want to read; it arrives at
  `data.result.result`. Write the code without `using` directives and with fully qualified types, because it compiles
  as a statement block, not a file. If it doesn't compile, look up the error here:

  | Error | Cause | Fix |
  | --- | --- | --- |
  | `CS0210` | A `using` directive, which the compiler reads as a resource-disposal statement | Remove the directive and qualify the types |
  | `CS0246` / `CS0103` | An unqualified type, such as `TerrainData` or `AssetDatabase` | Use the full name, such as `UnityEngine.TerrainData` or `UnityEditor.AssetDatabase` |
  | `CS0104` | A bare `Object`, which is ambiguous with `object` | Use `UnityEngine.Object` |
- Do only what's asked. Don't change unrelated assets or files.
- Never leave verification code in the user's script. Never build logging or detection they didn't ask for. See
  [Step 5](#step-5-check-the-result).
- Avoid long explanations.

## Step 1: Read the project and pick the route

1. Read the Editor version from `ProjectSettings/ProjectVersion.txt`.
2. List the terrains: name, `TerrainData` asset path, `GetPosition()`, `terrainData.size`, `heightmapResolution`,
   `alphamapResolution`, `detailResolution`, the terrain layer names in order, and the tree and detail prototypes.
3. Check for the region editing API that Unity 7.0 added:

   ```bash
   unity command script eval --code 'return System.Type.GetType("UnityEditor.TerrainTools.TerrainEditUtility, UnityEditor.TerrainModule") != null;'
   ```

4. If it returns `true` and the request changes heights or paints layers, read the docs as in step 2, then follow
   [Region edits in Unity 7.0+](references/region-edits.md) for those edits instead of steps 3 to 5, because the API
   widens regions to the grid, records Undo and reports what changed. It also covers snapshots, measuring the result
   and taking an edit back.
5. For everything else, and in an Editor where it returns `false`, go on with steps 2 to 5.

## Step 2: Read the docs

Before you go forward with a workflow or diagnosis:

1. Open and read the [documentation page(s)](#full-topic-map) that cover the specific subject related to what you
   intend to do or fix and check if you've missed anything.
2. Name the file(s) you read in your response.

This is because your training knowledge about Unity might be out of date, incorrect, or for the wrong Unity version.

### Full topic map

If the Editor install folder has a `Data/Documentation` folder (eg `...Unity/Hub/Editor/6000.6.0b2/Editor/Data/Documentation`),
read the html files from the `en/Manual` folder.

Otherwise the docs pages are online at `https://docs.unity.com/en-us/engine/<VERSION>/manual/creating-environments/`.
Prefer fetching the page directly (for example `WebFetch`) over searching (for example `WebSearch`): it is faster and
lands on the exact reference. Only fetch what you need, and only search if you don't have the exact URL. Replace `<VERSION>`
with the Unity version, eg `6000.3`, before fetching.

Before fetching, check that `<VERSION>` is listed as a `## Version` heading in https://docs.unity.com/en-us/engine/llms.txt.
If it isn't, use the docs.unity3d.com Manual instead. The two sites use different page names, so don't reuse the paths
below. Instead, find each page by its title in `https://docs.unity3d.com/<VERSION>/Documentation/Manual/docdata/toc.js`,
then fetch `https://docs.unity3d.com/<VERSION>/Documentation/Manual/<link>.html`, where `<link>` is the `link` value
next to the title.

- **Terrain** (`script-terrain.md`): the built-in Terrain tools and runtime features
  - Create and edit Terrains (`script-terrain/terrain-using-terrains.md`): add a Terrain and its tool overview
  - Create Neighbor Terrains (`script-terrain/terrain-create-neighbor-terrains.md`): add adjacent tiles that connect
  - Brushes (`script-terrain/class-brush.md`): brush shapes, size, opacity and custom brushes
  - Height (`script-terrain/terrain-height.md`): sculpting overview, built-in and Terrain Tools
    - Before you start (`script-terrain/terrain-height/terrain-intro-to-height.md`): scale and resolution to choose before sculpting
    - Sculpt with a brush (`script-terrain/terrain-height/terrain-basic-sculpting/terrain-raise-lower-terrain.md`): raise and lower areas
    - Set height (`script-terrain/terrain-height/terrain-basic-sculpting/terrain-set-height.md`): one height for an area or tile
    - Smooth height (`script-terrain/terrain-height/terrain-basic-sculpting/terrain-smooth-height.md`): soften sharp transitions
    - Stamp a shape (`script-terrain/terrain-height/terrain-basic-sculpting/terrain-stamp-terrain.md`): add or remove a set shape
    - Paint holes (`script-terrain/terrain-height/terrain-basic-sculpting/terrain-paint-holes.md`): openings for caves and tunnels
  - Working with Heightmaps (`script-terrain/terrain-heightmaps.md`): import and export RAW heightmaps
  - Textures and layers (`script-terrain/terrain-textures.md`): painting textures in layers
    - Terrain Layers (`script-terrain/terrain-textures/class-terrain-layer.md`): the layer asset and its textures
    - Paint Texture (`script-terrain/terrain-textures/terrain-paint-texture.md`): the Paint Texture tool
  - Trees (`script-terrain/terrain-trees.md`): tree types and how to make them
    - Add trees to the terrain (`script-terrain/terrain-trees/terrain-trees.md`): prototypes, mass place, Paint Trees settings
    - Add collision to trees (`script-terrain/terrain-trees/terrain-tree-colliders.md`): colliders on tree prototypes
  - Grass and other details (`script-terrain/terrain-grass.md`): detail prototypes, painting and density
  - Terrain Settings reference (`script-terrain/terrain-other-settings.md`): size, resolutions, distances, tree and detail settings
  - Using Terrain at runtime (`script-terrain/terrain-runtime.md`): create and change terrain from scripts
- **Terrain Tools package** (`terrain-tools.md`): extra sculpting, erosion and noise tools
  - Its tool pages are under `script-terrain/terrain-height/` (`terrain-effects.md`, `terrain-erosion.md`,
    `terrain-sculpt.md`, `terrain-transform.md`). Use them only when the project has `com.unity.terrain-tools`.

### API reference

The API is `UnityEngine.Terrain`, `UnityEngine.TerrainData`, `UnityEngine.TerrainLayer` and the tree and detail types,
part of the Unity Engine, and `UnityEditor.TerrainTools` from Unity 7.0. It is versioned by Unity version, so check the
project's Unity version before relying on a specific class or method.

1. Use the `unity-cli` skill to check the project's Unity version.
2. If the Editor install folder has a `Data/Documentation` folder (e.g. `.../Unity/Hub/Editor/6000.6.0b2/Editor/Data/Documentation`),
   grep the html files in the `en/ScriptReference` folder inside, and skip the remaining steps.
3. Otherwise, fetch and cache `https://docs.unity3d.com/<VERSION>/Documentation/ScriptReference/xrefmap.yml` (replace
   `<VERSION>` with the Unity version, e.g. `6000.3`). This file lists every public API member's fully qualified name
   as a `uid` (e.g. `uid: 'UnityEngine.TerrainData.SetHeights(System.Int32,System.Int32,System.Single[,])'`).
4. Grep the yml file locally for a class or method instead of refetching per lookup. The file is large (about 6 MB), so
   don't read the whole file.
5. Convert the `uid` to a markdown page: remove the parameters in brackets, lowercase it, replace `.` with `/`, and add
   `.md`. Then fetch `https://docs.unity.com/en-us/engine/<VERSION>/script-reference/<converted uid>`. For example,
   `UnityEngine.TerrainData.SetHeights(...)` => `https://docs.unity.com/en-us/engine/6000.3/script-reference/unityengine/terraindata/setheights.md`.
   All overloads are on the same page.
   - Links inside the pages start with `/engine/`. Add `https://docs.unity.com/en-us` before them.
   - If the page doesn't exist for that Unity version, use the `href` in the `xrefmap.yml` entry instead (e.g.
     `href: 'TerrainData.SetHeights.html'` => `https://docs.unity3d.com/6000.3/Documentation/ScriptReference/TerrainData.SetHeights.html`).

Always use the docs for the project's Unity version rather than relying on training knowledge, since APIs are
frequently marked obsolete between versions.

## Step 3: Make a restore point

Make a restore point you can roll back to if your changes fail, because terrain edits rewrite large binary assets that
a diff cannot show.

1. Save the TerrainData assets you will edit (`UnityEditor.AssetDatabase.SaveAssetIfDirty`), so the restore point keeps
   edits the user had not saved yet.
2. Run `git status`. If those assets are tracked and unchanged, the current commit is the restore point. Otherwise copy
   each one to `AgentBackups/` at the project root. Don't stash, and don't back up into `Temp/`, which Unity deletes on
   close. Name the restore point in your report.
3. Read the console's error count with `unity command console status --format json` and keep
   `groundTruth.consoleErrors`, because step 5 compares with it.

## Step 4: Edit

1. Write the edit to a file outside `Assets/`, such as `AgentScripts/EditTerrain.cs`, and run it with
   `unity command script eval --file <path>`, so Unity doesn't compile it as project source.
2. Make each request one undo step: start the script with `UnityEditor.Undo.IncrementCurrentGroup();`, call
   `UnityEditor.Undo.RegisterCompleteObjectUndo` on the `TerrainData` before you write to it (and on
   `terrainData.alphamapTextures` before you write paint), and end with
   `UnityEditor.Undo.SetCurrentGroupName("<what this request did>");`.
3. Add terrain layers with `terrainData.SetTerrainLayersRegisterUndo`, because assigning `terrainLayers` adds a texture
   Undo does not know about.
4. Write only the area the user named, with the `xBase`/`yBase` overloads, because rewriting a whole heightmap or
   alphamap erases work the user wanted to keep.
5. Check the values you write against this table, which lists what is easy to get wrong:

   | Data | What to know |
   | --- | --- |
   | Positions | Local to one tile: subtract the tile's `GetPosition()`, then divide by `terrainData.size` for a 0 to 1 value or scale to the map's resolution for an index. A feature that crosses tiles needs an edit on each tile |
   | Arrays | Heights, paint, details and holes are indexed `[z, x]` (row, then column), with the layer last for paint |
   | Heights | Values are 0 to 1 of `terrainData.size.y`, not meters. After `SetHeightsDelayLOD`, call `SyncHeightmap()` |
   | Paint | `SetAlphamaps` weights for each texel must add up to 1 across all layers |
   | Trees | `TreeInstance.position` is 0 to 1 on all three axes. Set `widthScale`, `heightScale`, `color` and `lightmapColor`, because their defaults are 0, which makes the tree invisible or black |
   | Details | Values are 0 to 255 coverage when `detailScatterMode` is `CoverageMode`, or 0 to 16 instances in `InstanceCountMode` |
   | Holes | `SetHoles` takes `true` for surface and `false` for a hole, but `IsHole` returns `true` for a hole |
   | Resolutions | Changing `heightmapResolution` or `alphamapResolution` rewrites existing heights or paint. Read the Terrain Settings page and keep the restore point first |

6. Save with `UnityEditor.AssetDatabase.SaveAssetIfDirty(terrainData)`.

## Step 5: Check the result

1. Read the console's error count again and compare `groundTruth.consoleErrors` with the count from step 3. Report both
   counts. If the command printed nothing, say you could not read the count; never report 0 errors you did not see.
2. Read back what you changed with `script eval`, and put the numbers in your report: heights at points inside the
   area (`TerrainData.GetInterpolatedHeight`), layer weights there, `treeInstanceCount`, detail values, holes or the
   setting's new value. Read the same just outside the area and check it did not change.
3. Stop there unless the user asked you to prove it works or you suspect a specific fault.
4. If you do enter Play mode, do it once only to chase a fault you already suspect. Read the world through
   `script eval` rather than adding logging. Take no screenshots as they take too much time.

If a check fails, go back and reread the [docs pages](#full-topic-map) to find out what you missed.

## Final report

Give the user a concise checklist:

- What you changed: the terrains, areas and settings, the values you chose that the user did not give, and the counts
  you read back.
- How to undo: the undo step names, and the restore point or snapshot.
- What you checked: the values inside and outside the area, and the console error counts before and after.
- Side effects: assets you created (layers, prototypes) and the scripts you left under `AgentScripts/`.
- Follow-ups: anything left for the user to decide or do, such as seams at tile edges you did not edit.
