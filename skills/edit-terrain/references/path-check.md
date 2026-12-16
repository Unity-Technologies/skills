# Path check

Gaps along the centre line and the painted width, for one straight segment on one tile, in that tile's local meters
(repeat per segment of a polyline, and per tile a path crosses; the part of the segment on other tiles is skipped).
The width is the layer's weight summed across the path at each meter of the segment, so short segments count too.
Set the asset path, the layer name, the segment's ends `a` and `b`, `width` and `blend` to those of the edit, as in
the skill's example:

```csharp
var data = UnityEditor.AssetDatabase.LoadAssetAtPath<UnityEngine.TerrainData>("Assets/Terrain/Island.asset");
int layer = System.Array.FindIndex(data.terrainLayers, l => l != null && l.name == "Sand");
var a = new UnityEngine.Vector2(200f, 300f); var b = new UnityEngine.Vector2(900f, 750f);
float width = 5f, blend = 0f;                                                  // the requested width and blend distance
int ar = data.alphamapResolution; float cellX = data.size.x / (ar - 1), cellZ = data.size.z / (ar - 1);
var maps = data.GetAlphamaps(0, 0, ar, ar);                                    // [z, x, layer]
System.Func<float, float, int> texel = (m, size) => UnityEngine.Mathf.Clamp(UnityEngine.Mathf.RoundToInt(m / size * (ar - 1)), 0, ar - 1);
System.Func<UnityEngine.Vector2, float> weightAt = q =>                       // the layer's weight between texel centres
{
    float fx = UnityEngine.Mathf.Clamp(q.x / cellX, 0f, ar - 1), fz = UnityEngine.Mathf.Clamp(q.y / cellZ, 0f, ar - 1);
    int x0 = UnityEngine.Mathf.Min((int)fx, ar - 2), z0 = UnityEngine.Mathf.Min((int)fz, ar - 2); float tx = fx - x0, tz = fz - z0;
    return UnityEngine.Mathf.Lerp(UnityEngine.Mathf.Lerp(maps[z0, x0, layer], maps[z0, x0 + 1, layer], tx),
                                  UnityEngine.Mathf.Lerp(maps[z0 + 1, x0, layer], maps[z0 + 1, x0 + 1, layer], tx), tz);
};
float length = UnityEngine.Vector2.Distance(a, b);
if (length < 0.01f) return "a and b are the same point";
var across = new UnityEngine.Vector2(a.y - b.y, b.x - a.x) / length;          // perpendicular to the segment
float reach = width / 2f + blend + 2f * UnityEngine.Mathf.Max(cellX, cellZ);  // every texel the paint can reach
float step = UnityEngine.Mathf.Min(cellX, cellZ) / 4f;
int count = UnityEngine.Mathf.Max(1, UnityEngine.Mathf.CeilToInt(length)), gaps = 0, points = 0; float widths = 0f;
for (int i = 0; i <= count; i++)                                               // a point per meter, ends included
{
    var p = UnityEngine.Vector2.Lerp(a, b, (float)i / count);
    if (p.x < 0f || p.y < 0f || p.x > data.size.x || p.y > data.size.z) continue; // on another tile
    int x = texel(p.x, data.size.x), z = texel(p.y, data.size.z); points++;
    for (int l = 0; l < data.alphamapLayers; l++) if (l != layer && maps[z, x, l] > maps[z, x, layer]) { gaps++; break; }
    for (float d = -reach; d <= reach; d += step)                              // the painted width across this point
    {
        var q = p + across * d;
        if (q.x >= 0f && q.y >= 0f && q.x <= data.size.x && q.y <= data.size.z) widths += weightAt(q) * step;
    }
}
if (points == 0) return "the segment is not on this tile";
return $"gaps {gaps}/{points}, painted width {widths / points:F1} m";
```

The width counts the layer's weight, so subtract what the layer already had there if the path crosses earlier paint.
