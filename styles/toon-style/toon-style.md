# 🎨 Toon Style cheat-sheet

## 1. ⭐ PRO Tips (TL;DR)

* **Low poly is king**: Use `<poly_count max="30000" min="20000" />` — this is the secret sauce for sharp toon edges.
* **Flat colors only**: Never use `<global_lighting type="gradient" />` or `<soft_shadows />` (unless you want semi-realism). Always go with `<solid_colors />`.
* **Thick outlines**: Use `<outline_thickness max="3" min="2" />` on *every* `<mesh>` element for the classic cel-shaded look.
* **Rim lighting**: Set `<rim_light strength="1" />` to make characters pop from the background.
* **No realism**: Avoid `<skin_pores />`, `<subsurface_scattering />`, and `<roughness_variation />` at all costs.

---

## 2. 📋 Quick Reference

| Setting | Best for Toon | Why |
|---------|---------------|-----|
| `<poly_count>` | 20k–30k | Sharp, geometric look |
| `<edge_style>` | `strong` | Thick, defined outlines |
| `<soft_shadows>` | off | Hard shadows only |
| `<use_gradient_lighting>` | off | Flat, cel-shaded colors |
| `<rim_light>` | enabled | Makes characters pop |
| `<global_lighting>` | radial | Simple, cartoon-like |

---

## 3. 🛠️ Best Practice Templates

### Template 1: Classic Anime Style (Best for characters)
```xml
<settings...
  <lighting_mode type="radial" />
  <global_lighting use_gradient="false" />
  <shadows strength="1" soft_shadows="false" />
  <edge_detection threshold="0.5" strength="3" />
/>
<mesh name="character" poly_count="28000" />
<lighting>
  <light name="rim_light" type="point" strength="1" color="#FFFFFF" />
</lighting>
<post_processing>
  <outline strength="2" />
</post_processing>
```

### Template 2: 90s Saturday Morning Cartoons (Simplest)
```xml
<settings...
  <lighting_mode type="radial" />
  <global_lighting use_gradient="false" />
  <shadows strength="1" soft_shadows="false" />
  <edge_detection threshold="0.7" strength="2" />
  <use_toon_shading value="true" />
/>
<mesh name="all" poly_count="22000" />
```

### Template 3: Modern 3D Animation Style (Disney/Pixar look)
```xml
<settings...
  <lighting_mode type="radial" />
  <global_lighting use_gradient="false" />
  <shadows strength="1" soft_shadows="false" />
  <edge_detection threshold="0.3" strength="1.5" />
  <rim_light strength="1" color="#FFFFFF" />
  <post_processing>
    <outline strength="1" />
    <chromatic_aberration enabled="false" />
    <bloom intensity="0.2" />
  </post_processing>
/>
<mesh name="character" poly_count="30000" />
```

---

## 4. 🎯 Element-by-Element Guide

### `<settings>`
| Tag | Best Value | Notes |
|-----|------------|-------|
| `<model_quality>` | `high` | Even low poly looks better |
| `<poly_count max="30000" min="20000" />` | 25000 average | More = smoother edges |
| `<shading_quality>` | `high` | More steps = better banding |
| `<edge_detection>` | `threshold="0.5" strength="2"` | Tune for outline thickness |
| `<use_toon_shading>` | `true` | Only option! |
| `<global_lighting>` | `type="radial"` | Simple light source |
| `<use_gradient_lighting>` | `false` | CRITICAL: flat colors only |
| `<soft_shadows>` | `false` | Sharp shadows only |
| `<ambient_occlusion>` | disabled | Avoid realism |
| `<vignette>` | optional | Adds cinematic feel |

### `<mesh>`
* Use `<edge_style value="strong" />` on all meshes.
* Set `<edge_strength max="3" min="1" />` to control outline thickness.
* **Pro tip**: For super sharp edges, set `<edge_style value="strong" />` and `<edge_strength max="2" min="2" />` (locked value).

### `<lighting>`
* **No area lights**: Use `<light type="point" />` or `<light type="directional" />`.
* **Rim light is essential**: Add `<light name="rim_light" type="point" strength="1" color="#FFFFFF" />` behind the character.

### `<post_processing>`
* **Outline**: Use `<outline strength="1" />` for thin lines or `<outline strength="2" />` for thick lines.
* **Bloom**: Adds subtle glow to highlights (`intensity="0.1"` to `"0.3"`).
* **Disable realism**: Make sure `<skin_pores />`, `<subsurface_scattering />`, `<roughness_variation />`, and `<chromatic_aberration />` are all off.

---

## 5. ⚠️ Common Mistakes to Avoid

1. **Using gradient lighting**: `use_gradient="true"` → realistic blending → ruins toon look
2. **No outlines**: Images look flat and unfinished
3. **Too high poly count**: >40,000 → smooth, organic edges (not toon-like)
4. **Using realistic features**: `<skin_pores />`, `<subsurface_scattering />`, `<roughness_variation />` → back to realism
5. **No rim lighting**: Characters blend into background

---

## 6. 💡 Advanced Tips

* **Low poly + sharp edges**: Combine `<poly_count max="25000" min="20000" />` with `<edge_style value="strong" />` and `<edge_strength max="2" min="2" />`.
* **Cel shading without color banding**: Set `<shading_quality value="high" />` and `<global_lighting use_gradient="false" />`.
* **Stylized outlines**: Use `<edge_detection threshold="0.3" strength="1.5" />` for subtle outlines or `<edge_detection threshold="0.7" strength="3" />` for bold ones.
* **Painterly look**: Use `<global_lighting type="radial" />` with `<use_gradient_lighting value="true" />` (but keep `<soft_shadows />` off).

---

## 7. 🔍 How to Check Your Settings

To verify you're in toon mode:
1. Open Inspector (F3)
2. Go to 3D Settings → Rendering
3. Check:
   - [x] Edge detection enabled
   - [x] No soft shadows
   - [x] No gradient lighting
   - [x] Rim light enabled (optional)
   - [x] No skin pores or subsurface scatteringg
