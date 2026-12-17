# Region edits in Unity 7.0+

Read this when the skill's step 1 found the terrain editing API and the request changes heights or paints layers.
The Editor's terrain editing API, `UnityEditor.TerrainTools.TerrainEditUtility`, changes a region of one Terrain tile
given in meters, widens the region to the grid cells it crosses, records the edit for Undo and reports what changed.
Drive it from C# run in the open Editor, so every change the user asked for can be undone with Ctrl+Z.

Links in this file are relative to its own folder, `references/`, and do not resolve to the skill directory.

## Contents

- Before you start
- 1\. Read the project context
- 2\. Turn the request into regions
- 3\. Edit
- 4\. Verify
- Terms
- Example
- When the user asks to take an edit back
- Final report
- Topic map

## Before you start

- Take a terrain snapshot before you edit, because it lets you check the edit and take back part of it later, even
  after other edits. If `unity command terrain` lists `snapshot`, `measure` and `restore`, run
  `unity command terrain snapshot --terrain <TerrainData asset path>` for each terrain you will edit, keep the name it
  returns and name it in your report. Then you need no other restore point.
- Snapshots stay in the project's `Library/` until deleted. Delete them only when the user asks, because a deleted
  snapshot cannot be brought back: run `unity command terrain delete_snapshots --terrain <path>` with
  `--names '["<snapshot>"]'` or `--all true`, first with `--dry-run true` to tell the user how many and how much space,
  then with `--confirm true`.
- If the project has no terrain commands, create a restore point you can roll back to if your changes fail, because
  terrain edits rewrite large binary assets that a diff cannot show. First save the TerrainData assets you will edit (`AssetDatabase.SaveAssetIfDirty`), so the
  restore point keeps edits the user had not saved yet. Then run `git status`: if the terrain assets are tracked and
  unchanged, the current commit is the
  restore point, so name it in your report. Otherwise, or if the project has no Git, save the open scene and copy each
  TerrainData asset you will edit to `AgentBackups/` at the project root, and name that copy. Don't stash, because a
  stash rewrites the asset on disk under the open Editor, and don't back up into `Temp/`, because Unity deletes that
  folder when the Editor closes.
- Read the console's error count before you edit: run `unity command console status --format json` and keep
  `groundTruth.consoleErrors`, because it counts every error the console holds, including older ones (step 4.3).
- Do only what's asked. Don't change unrelated assets or files. Avoid long explanations.
- Never leave verification code in the user's script. Never build logging or detection they didn't ask for.
- Before you go forward with an edit, open and read the [Topic map](#topic-map) page(s) for the types you will
  call. Name the page(s) you read in your response. This is because your training knowledge about Unity might be out
  of date, incorrect, or for the wrong Unity version.
- The `unity-cli` skill owns reaching the open Editor and running C# in it. Follow it for that; this skill only covers
  the terrain part.

## 1. Read the project context

Use the Editor version and the terrain list from the skill's step 1, because every position you pass is local to one
tile and the grid spacing decides how narrow a feature can be. If step 1's check for `TerrainEditUtility` returned
`false`, this file does not apply.

## 2. Turn the request into regions

1. Convert every position the user gives into the local meters of the tile it falls on: subtract the tile's
   `GetPosition()` x and z. If the user gives positions from the terrain's corner, they are already local.
2. Build one `TerrainRegion` per feature: `Path` for roads, trails and riverbeds, `Circle` or `Rectangle` for areas,
   `Intersect` to clip one region by another. Use `TerrainRegion.whole` only when the user asked to change the whole
   terrain, because a whole-terrain paint rewrites every texel and erases paint the user wanted to keep.
3. Compute the alphamap texel spacing, `size.x / (alphamapResolution - 1)` along x and
   `size.z / (alphamapResolution - 1)` along z, which differ on a terrain that is not square. If a path is narrower than a texel,
   the API widens it to the texels it crosses, so it comes out one to two texels wide: a 3 m path on 15.6 m texels
   paints about 16 to 31 m. Keep the resolution, paint at the requested width, then measure and report the painted
   width (step 4.2), because changing `alphamapResolution` resamples all existing paint and multiplies the texture
   memory, which the user did not ask for. In the report, name the resolution that would paint it at the requested
   width: the smallest power of two whose texel spacing along both x and z is at or below that width (4096 for a 3 m
   path on an 8 km terrain).
   Heights behave the same way on the heightmap grid (`size.x / (heightmapResolution - 1)`): a carve narrower than about
   two heightmap cells comes out shallower between samples, so measure the depth along it and report what you measured.
4. If a feature crosses several tiles, edit each tile with the same world shape converted to that tile's local
   meters, because the API edits one tile and does not blend across neighbors.
5. If the user gives no width or size, choose one that fits the use (a footpath about 2 m, a road 4 to 6 m) and say
   which you chose. Route paths around scene objects such as buildings, because painting or carving under them
   leaves them floating or buried.
6. For a stream or river, if the user gave a depth, carve that depth with `Lower` and report whether the bed runs
   downhill along its length, because the user's numbers come first. If they gave no depth, carve the bed with `Set`
   heights that fall steadily from source to mouth, because the ground between them can rise. Carving makes no water:
   say so in the report rather than adding water objects the user did not ask for.

## 3. Edit

1. Write the C# to a file outside `Assets/`, such as `AgentScripts/EditTerrain.cs`, and run it with
   `unity command script eval --file AgentScripts/EditTerrain.cs` (before Pipeline 0.10, `script eval_file --file`).
   Writing the file outside `Assets/` keeps Unity from compiling it as project source. Use fully qualified type names
   and no `using` lines, as the examples do, which every Pipeline version accepts. Keep the scripts there and list them
   in your report, because they record exactly what you ran.
2. Make all the edits of one request in one script run, so the request is one undo step; if you have to run a second
   editing script, say in the report how many Ctrl+Z steps the request takes. Start each script that edits with
   `UnityEditor.Undo.IncrementCurrentGroup();` and end it with
   `UnityEditor.Undo.SetCurrentGroupName("<what this request did>");`, because the API records into the current undo
   group: without the first call the edit joins the step before it, and one Ctrl+Z undoes more than this request.
   Give every request a name no earlier request used (name its features and places, and number the steps of a
   request that takes more than one), because taking an edit back relies on the name to tell requests apart.
3. If you have no snapshot, read the heights and alphamaps of each region with a margin of a few texels around it
   before the first edit, and keep them, because step 4.2 compares the result with them.
4. If the request needs a terrain layer the terrain does not have, create the `TerrainLayer` asset with
   `AssetDatabase.CreateAsset`, then add it with `terrainData.SetTerrainLayersRegisterUndo(layers, "Add terrain layer")`,
   because assigning `terrainLayers` directly adds an alphamap texture that Undo does not know about.
5. Change heights with `TerrainEditUtility.SculptHeights` and paint with `TerrainEditUtility.PaintLayers`, as in the
   [example](#example). Paint with the default `Blend` mode unless the user gave an exact weight, because `Set` at an
   opacity below 1 also lowers texels that already had more of the layer. When the user asks to flatten an area to a
   height, use the `Set` operation with that height; the `Flatten` operation levels to the region's own mean, minimum or
   maximum instead.
6. For changes the API does not make (trees, details, holes, resolutions), call
   `UnityEditor.Undo.RegisterCompleteObjectUndo` before writing, on the `TerrainData` and, for alphamap writes, on
   `terrainData.alphamapTextures` too, because Undo restores only the objects recorded and the paint lives in those
   textures.
7. Save with `UnityEditor.AssetDatabase.SaveAssetIfDirty(terrainData)`, because the API marks the asset dirty but does
   not save it. If you have no snapshot, then record a hash of each saved TerrainData file
   (`System.Convert.ToBase64String(System.Security.Cryptography.SHA256.Create().ComputeHash(System.IO.File.ReadAllBytes("<asset path>")))`)
   and keep it, because taking the edit back later needs it to tell whether anything changed the terrain after you.

## 4. Verify

1. Check each `TerrainEditResult`: `applied` must be `true` and `changedCount` above 0. If `applied` is `false`, the
   region missed the terrain or the edit changed nothing; recheck the local positions from step 2.1.
2. Read the result back where the user will see it, and put the numbers in your report:
   - With a snapshot, run `unity command terrain measure --terrain <path> --against <snapshot>` with the shape of each
     region you edited, in the same local meters (`--path '[[x,z],[x,z]]' --width <m>`, `--circle '[x,z,r]'` or
     `--region '[x0,z0,x1,z1]'`; widen it by any blend distance). `changedInside` gives the largest height change,
     `heights` the heights in the region, `coverage` the dominant layers, and for a path `alongPath` the grade and the
     layers along its centre line. `measure` and `restore` stop after 120 s by default; on large terrains, or along a
     long diagonal path, which reads its whole bounding box, pass a longer `--timeout`.
     With one region, `changedOutside` must show no change, because the user asked for nothing there.
     With several, each region's `changedOutside` also holds the others' edits, so check the whole
     request instead: run `measure --against` once with no shape, and its `changedInside.heightSamplesChanged` and
     `texelsChanged` must not exceed the sums of the regions' own counts (they equal them when the regions do not
     overlap). It replaces reading the heights and alphamaps outside `result.rect` yourself.
   - For a painted path, run the [path check](path-check.md): it counts centre-line points where the layer does not
     dominate (must be 0) and measures the painted width.
   - For `Raise` or `Lower`, read heights along the region before and after the edit with
     `TerrainData.GetInterpolatedHeight` (normalized x and z). Where the region applies at full strength (more than
     its blend distance and one heightmap cell inside its edge), check the difference is `amount` within two steps of
     the 16-bit heightmap (`2 * size.y / 65535`); for `Set`, check the heights equal `height` within the same
     tolerance. Nearer the edge, and along a carve narrower than about two heightmap cells (step 2.3), the change can
     be smaller: report the depth you measured there rather than treat it as a failure.
   - Read the heights and alphamaps just outside `result.rect` before and after the edit and check they did not
     change, because the user asked for nothing there. For a slope-limited paint, check flat ground a few degrees
     below the threshold, because the slope the rule uses and `TerrainData.GetSteepness` can differ by about a degree.
3. Check that the edit added no console errors: run `unity command console status --format json` again and compare
   `groundTruth.consoleErrors` with the count you read before you started. Report both counts and look into any errors
   added since. If the command printed nothing, say that you could not read the count; never report 0 errors you did
   not see. Stop there unless the user asked for proof or you suspect a specific fault; then enter Play mode only
   once to chase it, read the world through `script eval`, add no logging and take no screenshots.
4. If a check fails, go back and reread the [Topic map](#topic-map) pages for the call that failed before you try
   again, rather than retrying from memory.

## Terms

| Term | Meaning here |
| --- | --- |
| Region | A `TerrainRegion`: an area in meters, local to one Terrain tile, measured from its south-west corner |
| Texel | One cell of the terrain's alphamap; it is `size.x / (alphamapResolution - 1)` meters along x and `size.z / (alphamapResolution - 1)` along z |
| Painted width | How wide a painted path came out, from the [path check](path-check.md), which can be wider than asked |
| Flatten to a height | The `Set` operation with that `height`. The `Flatten` operation levels to the region's own mean, minimum or maximum |
| Alphamap resolution | `TerrainData.alphamapResolution`, shown as Control Texture Resolution in the Terrain Inspector |
| Undo step | One Ctrl+Z. Everything recorded between `Undo.IncrementCurrentGroup()` and the next increment |

## Example

A 5 m Sand path from (200, 300) to (900, 750) and a 10 m wide drainage ditch 2.5 m deep along (1200, 2000) to
(1800, 2400) with its bottom painted Sand, on the terrain whose data is `Assets/Terrain/Island.asset`, with positions from its corner:

```csharp
UnityEditor.Undo.IncrementCurrentGroup();
var data = UnityEditor.AssetDatabase.LoadAssetAtPath<UnityEngine.TerrainData>("Assets/Terrain/Island.asset");
int sand = System.Array.FindIndex(data.terrainLayers, l => l != null && l.name == "Sand");
var path = UnityEditor.TerrainTools.TerrainRegion.Path(new[] { new UnityEngine.Vector2(200f, 300f), new UnityEngine.Vector2(900f, 750f) }, 5f);
var painted = UnityEditor.TerrainTools.TerrainEditUtility.PaintLayers(data, path, new[] { new UnityEditor.TerrainTools.TerrainLayerPaintRule(sand) });
var stream = UnityEditor.TerrainTools.TerrainRegion.Path(new[] { new UnityEngine.Vector2(1200f, 2000f), new UnityEngine.Vector2(1800f, 2400f) }, 10f);
var carved = UnityEditor.TerrainTools.TerrainEditUtility.SculptHeights(data, stream,
    new UnityEditor.TerrainTools.TerrainSculptSettings(UnityEditor.TerrainTools.TerrainSculptOperation.Lower) { amount = 2.5f });
var bed = UnityEditor.TerrainTools.TerrainEditUtility.PaintLayers(data, stream, new[] { new UnityEditor.TerrainTools.TerrainLayerPaintRule(sand) });
UnityEditor.Undo.SetCurrentGroupName("Paint sand path, dig drainage ditch");
UnityEditor.AssetDatabase.SaveAssetIfDirty(data);
return $"path {painted.applied} {painted.changedCount}, ditch {carved.applied} {carved.changedCount}, bottom {bed.applied} {bed.changedCount}";
```

Measure the painted width with the [path check](path-check.md) and give it in the final report.

## When the user asks to take an edit back

1. If your edit's undo steps are still the latest ones, undo them with `UnityEditor.Undo.PerformUndo()`, then save
   the TerrainData, because that restores exactly what the edit changed and nothing else. Before each
   `PerformUndo()`, check that `UnityEditor.Undo.GetCurrentGroupName()` is a name you gave this request, and stop
   when it is not, because a step with another name belongs to other work. If you cannot tell, use step 2 or 3.
2. Otherwise, if you took a terrain snapshot before the edit, put it back only where that edit was:
   `unity command terrain restore --terrain <path> --name <snapshot>` with the shape you edited (the same `--path` and
   `--width`, `--circle` or `--region`, widened by any blend distance). Run it with `--dry-run true` first to see how
   many samples and texels it would change. Everything inside that shape goes back to the snapshot, so a later edit
   there is lost: if one is in the parts you restore, or you cannot tell, ask the user first. Nothing outside it
   changes. Use `--parts '["heights"]'` or `'["textures"]'` to take back only one, which can keep a later edit of
   the other. The restore is one undo step and saves the asset. If you lost the
   snapshot name, `unity command terrain list_snapshots --terrain <path>` lists the terrain's snapshots, one record
   each with the time it was taken (`takenAt`) and whether it still matches the terrain (`matches`); it writes nothing
   when the terrain has none. A snapshot that no longer matches cannot be restored.
3. Without a snapshot, restore from the restore point you made. Before you overwrite a terrain asset with it, save
   the TerrainData (`AssetDatabase.SaveAssetIfDirty`) and compare its file's hash with the one you recorded after your
   edit (step 3.7). If they differ, or you have no hash, stop and ask the user, because restoring the whole asset also
   removes any terrain work made after your edit, and a diff against the restore point shows your edit either way.
   If they match, overwrite the asset with the restore point and reimport it.
4. Check the result as in step 4.2 and report how you took it back.

## Final report

Give the user a short summary:

- What you changed: the terrains and regions, the settings you chose that the user did not give (slope thresholds,
  radii, blend distances), each result's `changedCount`, and the painted width of every path
  next to the width they asked for.
- How to undo: the undo step names you set, one per request, and the snapshot name, which `terrain restore` can put
  back later, whole or in part.
- What you checked: gaps and painted width of every path next to the width asked for, heights against the request,
  what changed outside the regions, the console error count.
- Side effects: terrain layers or assets you created, and the scripts you left under `AgentScripts/`.
- Follow-ups: paths that came out wider than asked and the alphamap resolution that would paint them at the requested
  width, seams at tile edges you did not edit, the snapshot or restore point to roll back to, and the space the
  terrain's snapshots take if `terrain snapshot` noted it.

## Topic map

Prefer fetching the page directly (for example `WebFetch`) over searching (for example `WebSearch`): it is faster and
lands on the exact reference. Only fetch what you need, and only search if you don't have the exact URL. Replace `<VERSION>`
with the following before fetching:

- **docs.unity.com**: The Unity version, eg `7000.0`

All pages are under `https://docs.unity.com/en-us/engine/<VERSION>/script-reference/unityeditor/terraintools/`.
The type pages list the members; open the member page for its signature before you call it.

| Topic | Page |
|-------|------|
| What the API guarantees: widening, undo group, single tile, saving, GPU heights, Play mode | `terraineditutility.md` |
| Changing heights: arguments and result | `terraineditutility/sculptheights.md` |
| Painting layers: rules, settings and result | `terraineditutility/paintlayers.md` |
| The texels an edit covers | `terraineditutility/getalphamapweights.md` |
| Regions in meters: Path, Circle, Rectangle, Intersect, whole | `terrainregion.md`, `terrainregion/path.md`, `terrainregion/circle.md`, `terrainregion/rectangle.md` |
| Sculpt operations, amount, height, falloff, blend distance | `terrainsculptsettings.md`, `terrainsculptsettings/ctor.md`, `terrainsculptoperation.md` |
| Paint rules: layer, opacity, height and slope ranges | `terrainlayerpaintrule.md`, `terrainlayerpaintrule/sloperange.md` |
| Blend mode, falloff, dominant layer filter | `terrainpaintsettings.md`, `terrainlayerblendmode.md` |
| What an edit reports | `terraineditresult.md` |
