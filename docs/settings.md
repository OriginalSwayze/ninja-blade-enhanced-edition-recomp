# Ninja Blade: Enhanced Edition: every setting

Every setting of `settings.ini` (next to the game), what it does, what it costs and what the Xbox 360
version did. The launcher's settings pages show the same text, and most settings are also in the game's
F1 menu and its PC Settings page. They apply while the game runs unless the
Restart line says otherwise.

Costs are the graphics card's time for a frame, measured on an NVIDIA GeForce RTX 4090 in the first
mission's rooftop fight unless the note says otherwise; on other graphics cards they differ, but they show what is light and what is heavy.

Higher is not always better. Many graphics settings go well past the original look at their top
values: shadows darker and wider, effects stronger, reflections shinier. That is on purpose, so you
can choose how strong each effect is, but the top is not the intended look and can look wrong in some
scenes. The presets and the defaults are the balanced choices; go up from there only as far as you like it.

| Page | Settings |
|---|---|
| [Graphics](#graphics) | 53 |
| [Display](#display) | 19 |
| [Audio](#audio) | 12 |
| [Controls](#controls) | 60 |
| [Gameplay](#gameplay) | 25 |
| [Advanced](#advanced) | 13 |
| All | 182 |

## Graphics

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Anti-Aliasing](#anti-aliasing-graphics-temporal_aa) | `graphics.temporal_aa` | Medium | Off (the console uses 2x MSAA) |
| [Upscaling Quality](#upscaling-quality-graphics-fsr_quality) | `graphics.fsr_quality` | None | Not applicable |
| [DLSS Model](#dlss-model-graphics-dlss_model) | `graphics.dlss_model` | Low | Not applicable |
| [Dynamic Resolution](#dynamic-resolution-graphics-dynamic_resolution) | `graphics.dynamic_resolution` | None | Not applicable |
| [MSAA](#msaa-graphics-msaa) | `graphics.msaa` | Low | 2x |
| [Edge Smoothing](#edge-smoothing-graphics-post_aa) | `graphics.post_aa` | Low | Off |
| [Texture Filtering](#texture-filtering-graphics-anisotropic) | `graphics.anisotropic` | None | The game's own |
| [Texture Packs](#texture-packs-graphics-texture_packs) | `graphics.texture_packs` | Low | Off (the game's own textures) |
| [Distant Detail](#distant-detail-graphics-small_objects) | `graphics.small_objects` | Low | Left out below 2 pixels |
| [Ambient Occlusion](#ambient-occlusion-graphics-ambient_occlusion) | `graphics.ambient_occlusion` | Low | Off (not in the Xbox 360 version) |
| [Contact Shadows](#contact-shadows-graphics-contact_shadows) | `graphics.contact_shadows` | Low | Off (not in the Xbox 360 version) |
| [Indirect Light](#indirect-light-graphics-indirect_light) | `graphics.indirect_light` | Low | Off (not in the Xbox 360 version) |
| [Shadow Softness](#shadow-softness-graphics-shadow_softness) | `graphics.shadow_softness` | Low | The game's filter |
| [Shadow Spread](#shadow-spread-graphics-shadow_spread) | `graphics.shadow_spread` | Medium | Off (not in the Xbox 360 version) |
| [Shadow Distance](#shadow-distance-graphics-shadow_distance) | `graphics.shadow_distance` | Low | 100% |
| [Fog Distance](#fog-distance-graphics-fog_distance) | `graphics.fog_distance` | Low | 100% |
| [Light Beams](#light-beams-graphics-light_beams) | `graphics.light_beams` | Low | Off (not in the Xbox 360 version) |
| [Light Beam Strength](#light-beam-strength-graphics-light_beam_strength) | `graphics.light_beam_strength` | None | None (not in the Xbox 360 version) |
| [Low Mist](#low-mist-graphics-low_mist) | `graphics.low_mist` | Low | Off (not in the Xbox 360 version) |
| [Simulated Fire](#simulated-fire-graphics-simulated_fire) | `graphics.simulated_fire` | Medium | Off (not in the Xbox 360 version) |
| [Ray-Traced Shadows](#ray-traced-shadows-graphics-ray_traced_shadows) | `graphics.ray_traced_shadows` | High | Off (not in the Xbox 360 version) |
| [Ray-Traced Occlusion](#ray-traced-occlusion-graphics-ray_traced_occlusion) | `graphics.ray_traced_occlusion` | Medium | Off (not in the Xbox 360 version) |
| [Ray-Traced Light](#ray-traced-light-graphics-ray_traced_light) | `graphics.ray_traced_light` | Medium | Off (not in the Xbox 360 version) |
| [Ray-Traced Reflections](#ray-traced-reflections-graphics-ray_traced_reflections) | `graphics.ray_traced_reflections` | High | Off (the game's fixed cube-map reflections) |
| [Reflective Surfaces](#reflective-surfaces-graphics-reflective_surfaces) | `graphics.reflective_surfaces` | Low | Off (not in the Xbox 360 version) |
| [Path Tracing](#path-tracing-graphics-path_tracing) | `graphics.path_tracing` | Medium | Off (not in the Xbox 360 version) |
| [Path-Traced Bounce](#path-traced-bounce-graphics-path_traced_bounce) | `graphics.path_traced_bounce` | None | Not applicable |
| [Path-Traced Corners](#path-traced-corners-graphics-path_traced_corners) | `graphics.path_traced_corners` | None | Not applicable |
| [Full Path Tracing](#full-path-tracing-graphics-full_path_tracing) | `graphics.full_path_tracing` | High | Off (not in the Xbox 360 version) |
| [Full Path Tracing Strength](#full-path-tracing-strength-graphics-full_path_strength) | `graphics.full_path_strength` | None | Not applicable |
| [Sharpening](#sharpening-graphics-sharpening) | `graphics.sharpening` | None | Off |
| [Console Gamma](#console-gamma-graphics-console_gamma_ramp) | `graphics.console_gamma_ramp` | None | On |
| [Highlights](#highlights-graphics-tonemapping) | `graphics.tonemapping` | Low | Clipped |
| [Movies](#movies-graphics-movies) | `graphics.movies` | None | Bilinear |
| [Menus and Text](#menus-and-text-graphics-menus) | `graphics.menus` | Low | 1280x720 |
| [Text Outline](#text-outline-graphics-text_outline) | `graphics.text_outline` | Low | Off |
| [Dark Areas](#dark-areas-graphics-dark_areas) | `graphics.dark_areas` | Low | Off |
| [Exposure](#exposure-graphics-exposure) | `graphics.exposure` | Low | 0.00 |
| [Saturation](#saturation-graphics-saturation) | `graphics.saturation` | Low | 100% |
| [Colour Temperature](#colour-temperature-graphics-temperature) | `graphics.temperature` | Low | 0 |
| [Gamma](#gamma-graphics-gamma) | `graphics.gamma` | None | 1.00 |
| [Brightness](#brightness-graphics-brightness) | `graphics.brightness` | None | 0.00 |
| [Contrast](#contrast-graphics-contrast) | `graphics.contrast` | None | 1.00 |
| [Depth of Field](#depth-of-field-effects-depth_of_field) | `effects.depth_of_field` | None | 100% |
| [Motion Blur](#motion-blur-effects-motion_blur) | `effects.motion_blur` | None | 100% |
| [Bloom](#bloom-effects-bloom) | `effects.bloom` | None | 100% |
| [Film Grain](#film-grain-effects-film_grain) | `effects.film_grain` | None | 100% |
| [Vignette](#vignette-effects-vignette) | `effects.vignette` | None | 100% |
| [Zoom Blur](#zoom-blur-effects-zoom_blur) | `effects.zoom_blur` | None | 100% |
| [Lens Distortion](#lens-distortion-effects-lens_distortion) | `effects.lens_distortion` | None | 100% |
| [Colour Grading](#colour-grading-effects-colour_grading) | `effects.colour_grading` | None | Original |
| [Neutral Colour Strength](#neutral-colour-strength-effects-neutral_colour_strength) | `effects.neutral_colour_strength` | None | Not applicable |
| [Ken's Afterimage](#kens-afterimage-effects-afterimage) | `effects.afterimage` | None | Original |

### Anti-aliasing and upscaling

#### Anti-Aliasing <a id="anti-aliasing-graphics-temporal_aa"></a>

Smooths jagged edges, see-through textures such as fences, and shimmering detail by blending each frame with the ones before it, following the motion of the camera and the characters. TAA is the lightest; AMD FSR works on any graphics card and keeps more fine detail and bright edges; NVIDIA DLSS (DLAA at native size) measured closer to a supersampled picture than FSR in most modes. While any of them is on, MSAA and Edge Smoothing are set aside; particles, effects, the HUD and the menus are left as they are, and very fast movement can leave faint trails. Choosing DLSS also starts NVIDIA's driver component and its updater.

* **settings.ini:** `[graphics]` `temporal_aa`
* **Values:** `off`: Off; `taa`: TAA; `fsr`: AMD FSR; `dlss`: NVIDIA DLSS
* **Default:** `off`
* **Xbox 360:** Off (the console uses 2x MSAA)
* **Cost:** Medium. The whole frame at 2560x1440: 1.11 ms without, TAA 1.25, FSR at native size 1.65, DLSS at native size (DLAA) 1.80. TAA alone is light: 0.03 ms at 1280x720, 0.12 at 2560x1440, 0.33 at 3840x2160.
* **Needs:** AMD FSR: its files next to the game and Microsoft's Visual C++ 2015-2022 runtime (x64). NVIDIA DLSS: a GeForce RTX graphics card and its file next to the game. Without them, TAA draws instead.
* **Restart:** No

#### Upscaling Quality <a id="upscaling-quality-graphics-fsr_quality"></a>

Below Native, the 3D scene is drawn smaller than the internal resolution and FSR or DLSS rebuilds it at full size: faster on the graphics card, a little softer and less steady the smaller it is. The HUD, the menus, the particles and the effects stay at full size. Quality suits most players; the smaller modes are for 4K and above. At more usual sizes, a lower Internal Resolution with TAA was as fast in tests, which is why the Low and Medium presets do that instead.

* **settings.ini:** `[graphics]` `fsr_quality`
* **Values:** `native`: Native (DLAA with DLSS); `quality`: Quality (1.5x smaller each way); `balanced`: Balanced (1.7x); `performance`: Performance (2x); `ultra_performance`: Ultra Performance (3x)
* **Default:** `native`
* **Xbox 360:** Not applicable
* **Cost:** None. Saves time at very high resolutions: the whole frame at 5120x2880 with FSR was 7.5 ms at Native, 6.0 at Quality, 5.4 at Performance and 5.1 at Ultra Performance. Up to 3840x2160, upscaling was never faster than TAA at full size.
* **Needs:** Anti-Aliasing set to AMD FSR or NVIDIA DLSS
* **Restart:** No

#### DLSS Model <a id="dlss-model-graphics-dlss_model"></a>

Which of NVIDIA's DLSS models rebuilds the picture. Automatic uses L at Ultra Performance and M otherwise, NVIDIA's own choice; K is the older DLSS 4 model and the lightest. The NVIDIA app can put its own choice in place of this one for every game (Graphics, DLSS override - model presets); the menu says which model really runs.

* **settings.ini:** `[graphics]` `dlss_model`
* **Values:** `automatic`: Automatic (DLSS 4.5); `m`: M (DLSS 4.5); `l`: L (DLSS 4.5, slower); `k`: K (DLSS 4)
* **Default:** `automatic`
* **Xbox 360:** Not applicable
* **Cost:** Low. The DLSS pass at 5120x2880: Quality with K 2.03 ms, Performance with M 2.61 ms, Ultra Performance with L 2.03 ms. The DLSS 4.5 models cost more than K.
* **Needs:** Anti-Aliasing set to NVIDIA DLSS
* **Restart:** No

#### Dynamic Resolution <a id="dynamic-resolution-graphics-dynamic_resolution"></a>

The frame rate the graphics card should keep up. When it cannot, the 3D scene is drawn smaller, down to a third of the picture each way (half with DLSS), and larger again once there is time, up to Upscaling Quality's size. It never aims above the Frame Rate setting, and it cannot help where the processor is the limit. It has no effect at Ultra Performance, or with DLSS at Performance, as there is no smaller size; with NVIDIA's frame generation the generation's own time is not counted.

* **settings.ini:** `[graphics]` `dynamic_resolution`
* **Values:** `off`: Off; `30`: 30 fps; `60`: 60 fps; `90`: 90 fps; `120`: 120 fps; `144`: 144 fps; `165`: 165 fps; `240`: 240 fps; or 30 to 500
* **Default:** `off`
* **Xbox 360:** Not applicable
* **Cost:** None. Saves time, and uses more video memory (each size has its own textures). Aiming at 144 fps at 5120x2880, the whole frame took 7.48 ms on average at a fixed size and 5.28 ms with it.
* **Needs:** Anti-Aliasing set to AMD FSR or NVIDIA DLSS
* **Restart:** No

#### MSAA <a id="msaa-graphics-msaa"></a>

Multisample anti-aliasing smooths the edges of the 3D scenes by drawing several samples at each edge pixel. It does not reach see-through textures, shiny highlights or the effects; Edge Smoothing or temporal anti-aliasing handle those. Original gives the scenes the 2x the Xbox 360 used.

* **settings.ini:** `[graphics]` `msaa`
* **Values:** `original`: Original (2x, as on the Xbox 360); `off`: Off; `2`: 2x; `4`: 4x; `8`: 8x
* **Default:** `original`
* **Xbox 360:** 2x
* **Cost:** Low. At 2560x1440: 2x nothing measurable, 8x 0.12 ms more than none.
* **Needs:** Anti-Aliasing off (MSAA is set aside while TAA, FSR or DLSS is on)
* **Restart:** No

#### Edge Smoothing <a id="edge-smoothing-graphics-post_aa"></a>

Smooths the jagged edges MSAA leaves, such as see-through textures, shiny highlights and the game's effects, as a pass over the finished 3D picture; the HUD and the menus stay sharp. FXAA smooths more and softens the picture a little; SMAA keeps more of the detail. SMAA with about 50% Sharpening looks about as sharp as no anti-aliasing.

* **settings.ini:** `[graphics]` `post_aa`
* **Values:** `off`: Off; `fxaa`: FXAA; `smaa`: SMAA
* **Default:** `off`
* **Xbox 360:** Off
* **Cost:** Low. At 2560x1440: FXAA 0.03 ms, SMAA 0.06 ms.
* **Needs:** Anti-Aliasing off (set aside while TAA, FSR or DLSS is on)
* **Restart:** No

### Textures and detail

#### Texture Filtering <a id="texture-filtering-graphics-anisotropic"></a>

Keeps textures sharp on surfaces seen at a slant, such as floors, roads and walls stretching away from the camera. Original uses the game's own filtering, which blurs them with distance. 16x cost nothing measurable in tests.

* **settings.ini:** `[graphics]` `anisotropic`
* **Values:** `game`: Original; `2`: 2x anisotropic; `4`: 4x anisotropic; `8`: 8x anisotropic; `16`: 16x anisotropic
* **Default:** `game`
* **Xbox 360:** The game's own
* **Cost:** None. 16x: nothing measurable at 2560x1440.
* **Restart:** No

#### Texture Packs <a id="texture-packs-graphics-texture_packs"></a>

Uses the textures in the mods\textures folder next to the game in place of the game's own, for example sharper upscaled ones. Each file is matched by what the game's texture holds, so it is replaced wherever it appears. With no files there, nothing changes. Off shows the Xbox 360's textures, as does comparing with the original (F2).

* **settings.ini:** `[graphics]` `texture_packs`
* **Values:** `on`: On; `off`: Off
* **Default:** `on`
* **Xbox 360:** Off (the game's own textures)
* **Cost:** Low. Video memory: replacements are kept beside the game's own textures, which stay loaded.
* **Needs:** Texture files in the mods\textures folder next to the game
* **Restart:** No

#### Distant Detail <a id="distant-detail-graphics-small_objects"></a>

The game leaves out a character, a piece of the city or an object once it covers less than about 2x2 pixels of the Xbox 360's 1280x720 picture. At a higher resolution that is still the same size on screen (6 pixels at 4K), so distant detail drops out where it would still show. Always drawn keeps it; the Medium preset and above turn it on.

* **settings.ini:** `[graphics]` `small_objects`
* **Values:** `culled`: Left out below 2 pixels; `drawn`: Always drawn
* **Default:** `culled`
* **Xbox 360:** Left out below 2 pixels
* **Cost:** Low. Costs very little.
* **Restart:** No

### Lighting and shadows

#### Ambient Occlusion <a id="ambient-occlusion-graphics-ambient_occlusion"></a>

Soft shade where surfaces meet and in creases and corners: under Ken's feet, along walls, between crates. It is worked out from the depth of the 3D scene (the GTAO method) and laid under the particles, fire and the game's own effects. Ray-Traced Occlusion can take its place.

* **settings.ini:** `[graphics]` `ambient_occlusion`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. 0.10 ms at 2560x1440.
* **Restart:** No

#### Contact Shadows <a id="contact-shadows-graphics-contact_shadows"></a>

Small, sharp shadows from the main light (the moon or the sun) where things touch: feet on the floor, crates on the ground, posts along a railing. The game's own shadows are too coarse for these. They are worked out from the 3D scene's depth, together with the ambient occlusion.

* **settings.ini:** `[graphics]` `contact_shadows`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. 0.01 ms more than ambient occlusion alone at 2560x1440 (they share their passes).
* **Restart:** No

#### Indirect Light <a id="indirect-light-graphics-indirect_light"></a>

Light that nearby surfaces bounce onto each other, in their colours: a warm glow on a wall beside a lit floor, the colour of a sign on the ledge under it. It reaches about half a metre and works from the picture itself, so it is subtle at night. It is left out while Ninja Vision is on. Ray-Traced Light can take its place with a much longer reach.

* **settings.ini:** `[graphics]` `indirect_light`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. 0.06 ms more at 2560x1440; 0.25 to 0.35 ms more at 5120x2880.
* **Restart:** No

#### Shadow Softness <a id="shadow-softness-graphics-shadow_softness"></a>

How wide the soft edge of the shadows is. The game's own filter blurs the edge over 2 texels of its shadow maps, which are drawn at the internal resolution, so the higher the resolution, the sharper and more jagged the edges (at 4x a quarter as wide as on the Xbox 360). 100% is as soft as on the Xbox 360 at any resolution; 200-400% is softer still, and 400% also smooths away the cross-hatched pattern the game's filter leaves on characters.

* **settings.ini:** `[graphics]` `shadow_softness`
* **Values:** `0`: Original (the game's filter); or 0% to 400% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** The game's filter
* **Cost:** Low. 0.02 ms at 100% (2560x1440); more the softer and the higher the resolution.
* **Restart:** No

#### Shadow Spread <a id="shadow-spread-graphics-shadow_spread"></a>

A new look: as in real light, shadows stay sharp where things touch the ground and get softer the further they fall from what casts them: a giant's fist leaves a crisp shadow where it rests and a soft one where his arm is high. Off keeps the game's look, the same soft edge everywhere. 100% is a natural light; 200% a broader, softer one. It starts from the edge Shadow Softness sets. It needs no ray tracing, and ray-traced shadows already do this.

* **settings.ini:** `[graphics]` `shadow_spread`
* **Values:** `0`: Off; or 0% to 200% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. At 4K on an RTX 4090: about 0.3 ms a frame in open places, up to about 2 ms where wide soft shadows cover the floor. Less at lower resolutions.
* **Restart:** No

#### Shadow Distance <a id="shadow-distance-graphics-shadow_distance"></a>

How far away shadows are still drawn. Each place in the game sets its own distance (60 m in the rooftop fight, 150 m in the first cutscene, about 300 m in other places); 200% reaches twice as far. The farthest shadows share the same part of the shadow map, so they get coarser and can shimmer as they reach further out.

* **settings.ini:** `[graphics]` `shadow_distance`
* **Values:** 100% to 300% (the menus step by 50)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** Low. Nothing measurable at 150%.
* **Restart:** No

#### Fog Distance <a id="fog-distance-graphics-fog_distance"></a>

How far you can see before the fog closes in. The game draws everything in view however far away, and its fog is the horizon and part of its look; 200% starts and thickens the fog twice as far out. Far away it may show the edges of a place the fog was hiding.

* **settings.ini:** `[graphics]` `fog_distance`
* **Values:** 100% to 300% (the menus step by 50)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** Low. Not measured. The game draws everything in view either way.
* **Restart:** No

#### Light Beams <a id="light-beams-graphics-light_beams"></a>

A new look: the main light (the moon or the sun) shows in the air, in shafts where it falls through windows, broken walls and beams. It is strongest indoors and faint in the open, and where that light does not reach, as in closed tunnels, nothing changes. Higher settings are finer. It needs no ray tracing.

* **settings.ini:** `[graphics]` `light_beams`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. On an RTX 4090, Low, Medium and High took 0.2, 0.25 and 0.35 ms a frame at 1440p, and 0.4, 0.55 and 0.7 ms at 4K.
* **Restart:** No

#### Light Beam Strength <a id="light-beam-strength-graphics-light_beam_strength"></a>

How strong the light beams look. 100% is the usual look; lower is subtler, higher thicker. It does not change the speed.

* **settings.ini:** `[graphics]` `light_beam_strength`
* **Values:** 25% to 200% (the menus step by 5)
* **Default:** `100`
* **Xbox 360:** None (not in the Xbox 360 version)
* **Cost:** None
* **Needs:** Light Beams on
* **Restart:** No

#### Low Mist <a id="low-mist-graphics-low_mist"></a>

A new look: a thin mist over the floor Ken stands on, lit by the main light. It follows him up stairs and slopes, and fades out and in again where he falls or climbs far.

* **settings.ini:** `[graphics]` `low_mist`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. On an RTX 4090 about 0.4 ms a frame at 4K on its own; with Light Beams on, next to nothing more.
* **Restart:** No

#### Simulated Fire <a id="simulated-fire-graphics-simulated_fire"></a>

A new look: the game's flames become real, moving fire. It rises and curls, wraps around what is in it, bends and tears when a sword or a body sweeps through, and lights what is near, smoke too. Off shows the game's own flat flame pictures. Higher settings are finer. Explosions keep the game's look. It needs no ray tracing.

* **settings.ini:** `[graphics]` `simulated_fire`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. Only while something burns. On an RTX 4090 about 0.3 ms a frame at Low, about 1 ms at Medium and 1.5 to 3 ms at High, much the same from 1080p to 4K.
* **Restart:** No

### Ray tracing

#### Ray-Traced Shadows <a id="ray-traced-shadows-graphics-ray_traced_shadows"></a>

The main light's shadows are traced as rays instead of read from the game's shadow maps: sharp and steady at any resolution, as far as the game's shadows reach, cast by the same things as in the original, without the maps' jagged, cross-hatched edges. With TAA, FSR or DLSS on, their edges also soften with distance, more with a higher Shadow Softness. Higher settings trace more rays for smoother edges. The Ultra preset sets it to High.

* **settings.ini:** `[graphics]` `ray_traced_shadows`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** High. Up to 0.5 ms at Low, 1.0 ms at Medium and 1.9 ms at High at 2560x1440 (1, 2 or 4 rays a pixel), of which 0.15 to 0.19 ms builds the scene of what casts shadows.
* **Needs:** A graphics card with DirectX Raytracing 1.1
* **Restart:** No

#### Ray-Traced Occlusion <a id="ray-traced-occlusion-graphics-ray_traced_occlusion"></a>

Ambient occlusion worked out by tracing rays through the scene itself instead of reading the picture's depth: soft shade where surfaces meet, also from things outside the picture or hidden behind something, and further out. It takes the place of Ambient Occlusion and uses its strength (full if that is off). Higher settings trace more rays (1, 2 or 4), for less noise in motion. The Ultra preset sets it to High.

* **settings.ini:** `[graphics]` `ray_traced_occlusion`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. At 2560x1440: 0.15 to 0.17 ms at Low, 0.23 to 0.26 at Medium, 0.39 to 0.44 at High, plus 0.21 to 0.24 ms to build the scene the rays search, which all the ray-traced effects share (the depth-based occlusion: 0.13 ms).
* **Needs:** A graphics card with DirectX Raytracing 1.1
* **Restart:** No

#### Ray-Traced Light <a id="ray-traced-light-graphics-ray_traced_light"></a>

Light that surfaces up to 10 metres apart bounce onto each other, in their colours, traced through the scene itself: the undersides and dark sides of things take the colour of the floor and the lamps around them. It remembers the colours of places that have left the picture. It takes the place of Indirect Light and uses its strength (full if that is off), and is left out while Ninja Vision is on. Higher settings trace more rays, for less noise in motion. The Ultra preset sets it to High.

* **settings.ini:** `[graphics]` `ray_traced_light`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. At 2560x1440: 0.06 to 0.27 ms at Low, 0.06 to 0.39 at Medium, 0.06 to 0.63 at High, plus the shared scene. Occlusion, shadows and light all at Medium: 0.5 to 1.9 ms more than none at 2560x1440, 1.1 to 5.8 ms at 5120x2880.
* **Needs:** A graphics card with DirectX Raytracing 1.1
* **Restart:** No

#### Ray-Traced Reflections <a id="ray-traced-reflections-graphics-ray_traced_reflections"></a>

Glass, metal and the other surfaces that reflect in the game show the scene itself, traced as rays, instead of the game's fixed pictures of office towers and streets. What a ray finds takes its colour from the previous frame, so things outside the picture are not found, and there the game's own reflection stays. Higher settings trace more rays (1, 2 or 4 a pixel) for sharper, steadier reflections. The Ultra preset sets it to High.

* **settings.ini:** `[graphics]` `ray_traced_reflections`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (the game's fixed cube-map reflections)
* **Cost:** High. 0.4 to 0.7 ms at 1280x720 at High, up to 1.3 ms in the busiest fight. At 5120x2880 with every ray-traced effect at High, turning reflections off took the frame from 14.4 to 11.0 ms.
* **Needs:** A graphics card with DirectX Raytracing 1.1
* **Restart:** No

#### Reflective Surfaces <a id="reflective-surfaces-graphics-reflective_surfaces"></a>

A new look: surfaces that are shiny in the game but never reflected, such as floors, tiles, walls and armour, reflect the scene too, more at each setting, by how shiny the game made them and the angle you see them at. Off keeps only the game's own reflective surfaces. No preset turns it on.

* **settings.ini:** `[graphics]` `reflective_surfaces`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. Not measured on its own; the reflections' figures were taken with it at High.
* **Needs:** Ray-Traced Reflections on
* **Restart:** No

### Path tracing

#### Path Tracing <a id="path-tracing-graphics-path_tracing"></a>

A new look, after the light of Dark Souls II: Scholar of the First Sin. Rays find how open each place is: the game's fill lights, ambient light and baked light stay as they were in the open, fall off in corners, under overhangs and against walls, and light from what is around bounces back in its colours. Higher settings trace more rays, for a steadier picture. It changes the game's look, so no preset turns it on or off.

* **settings.ini:** `[graphics]` `path_tracing`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. About 0.4 ms a frame at any level: 0.91 ms off, 1.30 to 1.37 ms on, in the rooftop fight.
* **Needs:** A graphics card with DirectX Raytracing 1.1
* **Restart:** No

#### Path-Traced Bounce <a id="path-traced-bounce-graphics-path_traced_bounce"></a>

Makes the light that comes back from what is around stronger and warmer, so lit floors, fire and lamps spill their colours onto nearby walls, people and corners. It eases off before it can burn out into white patches. In the rooftop fight Low, Medium and High made the picture 4, 13 and 20% brighter; Off is path tracing's own.

* **settings.ini:** `[graphics]` `path_traced_bounce`
* **Values:** `off`: Off (path tracing's own); `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Not applicable
* **Cost:** None. Costs nothing more than path tracing.
* **Needs:** Path Tracing on
* **Restart:** No

#### Path-Traced Corners <a id="path-traced-corners-graphics-path_traced_corners"></a>

Deepens the shade where the world is shut in: in corners, under overhangs and against walls, while open ground keeps the game's light. Each step makes enclosed places darker; with High and a strong bounce the picture is about as bright as the game's, with the light moved from the corners to the open. Off is path tracing's own.

* **settings.ini:** `[graphics]` `path_traced_corners`
* **Values:** `off`: Off (path tracing's own); `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Not applicable
* **Cost:** None. Costs nothing more than path tracing.
* **Needs:** Path Tracing on
* **Restart:** No

#### Full Path Tracing <a id="full-path-tracing-graphics-full_path_tracing"></a>

A new look: all the light in the 3D picture is worked out anew by following rays from every pixel. Every lamp, lantern, window, explosion and the moon light the place and throw real shadows, and the light bounces on in the colours of what it meets. NVIDIA's DLSS Ray Reconstruction cleans the picture. It takes the place of the other ray-traced effects, Path Tracing, Ambient Occlusion, Contact Shadows, Indirect Light, Shadow Softness, Shadow Spread and Dynamic Resolution; they come back when it is off. Higher settings follow more rays. If it runs slowly, set DLSS to Quality or Performance. Ninja Vision keeps the game's own light. Presets leave it as it is; while it is on, it runs whenever DLSS is the anti-aliasing.

* **settings.ini:** `[graphics]` `full_path_tracing`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** High. The most demanding setting. On an RTX 4090 at 1440p, Medium took the whole frame from about 2.7 to 10 to 14 ms with DLSS at Native, and to about 6 ms at Performance.
* **Needs:** NVIDIA DLSS as the anti-aliasing (a GeForce RTX graphics card)
* **Restart:** No

#### Full Path Tracing Strength <a id="full-path-tracing-strength-graphics-full_path_strength"></a>

How much of the path-traced light there is, the rest the game's own. 100% is all of it; lower keeps the picture closer to the original.

* **settings.ini:** `[graphics]` `full_path_strength`
* **Values:** 10% to 100% (the menus step by 5)
* **Default:** `100`
* **Xbox 360:** Not applicable
* **Cost:** None. It does not change the speed.
* **Needs:** Full Path Tracing on
* **Restart:** No

### Picture

#### Sharpening <a id="sharpening-graphics-sharpening"></a>

Brings back detail in the 3D picture that the game's soft look, anti-aliasing and scaling smooth away; the HUD and the menus stay as they are. It is contrast-adaptive (AMD's CAS method), so edges sharpen with little haloing. Around 50% is a good start.

* **settings.ini:** `[graphics]` `sharpening`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off
* **Cost:** None. The frame timing did not change in tests.
* **Restart:** No

#### Console Gamma <a id="console-gamma-graphics-console_gamma_ramp"></a>

The Xbox 360 sends every frame through a gamma curve the game sets, which gives darker shadows, as on a TV. Off shows the frame as the game drew it, a little lighter in the dark parts.

* **settings.ini:** `[graphics]` `console_gamma_ramp`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** On
* **Cost:** None
* **Restart:** No

#### Highlights <a id="highlights-graphics-tonemapping"></a>

What happens to light brighter than white, which the game draws but the Xbox 360 clips, so lit windows, lamps, fire and sparks come out as flat white shapes. Soft roll-off keeps that light and eases the brightest part of the picture into white, so highlights keep their shape and colour; everything darker and the HUD stay as they are. For SDR screens.

* **settings.ini:** `[graphics]` `tonemapping`
* **Values:** `original`: Clipped; `soft`: Soft roll-off
* **Default:** `original`
* **Xbox 360:** Clipped
* **Cost:** Low. Not measured; it draws the game's final colour pass twice.
* **Needs:** HDR off (HDR shows the highlights itself)
* **Restart:** No

#### Movies <a id="movies-graphics-movies"></a>

The game's pre-rendered movies are 1280x720. At a higher internal resolution the Xbox 360's filter stretches them soft; Sharp draws each movie frame again from the same picture with a sharper filter, the colours converted exactly as the game does. At 2x it measured 28% sharper.

* **settings.ini:** `[graphics]` `movies`
* **Values:** `original`: Bilinear; `sharp`: Sharp (Catmull-Rom)
* **Default:** `original`
* **Xbox 360:** Bilinear
* **Cost:** None. Only while a movie plays; not measured.
* **Restart:** No

#### Menus and Text <a id="menus-and-text-graphics-menus"></a>

The menus, the HUD, the button prompts and the captions. 1280x720 lays them out for the Xbox 360's picture and stretches them, so at higher resolutions their letters are soft and stepped, with thin stray lines beside some. Sharp lays them out for the internal resolution, so text and shapes are drawn crisply in the same places. The button icons are small pictures and stay as they are unless a texture pack replaces them.

* **settings.ini:** `[graphics]` `menus`
* **Values:** `original`: 1280x720; `sharp`: Sharp
* **Default:** `sharp`
* **Xbox 360:** 1280x720
* **Cost:** Low. About the same as 1280x720 in tests: 14.1 ms against 13.6 ms a frame in the rooftop fight at 5120x2880.
* **Restart:** No

#### Text Outline <a id="text-outline-graphics-text_outline"></a>

A dark line around the light letters of the captions, subtitles, HUD and menus. The game gives them only a thin shadow, so pale words can be lost over a bright floor or light clothes.

* **settings.ini:** `[graphics]` `text_outline`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Off
* **Cost:** Low
* **Restart:** No

#### Dark Areas <a id="dark-areas-graphics-dark_areas"></a>

Makes the dark parts of the 3D picture lighter, so you can see into them. Black stays black, colours keep their tint, and bright parts, the menus and the pre-rendered movies do not change. Medium is a good start; High shows the most but takes some of the mood from the night.

* **settings.ini:** `[graphics]` `dark_areas`
* **Values:** `off`: Off; `low`: Low; `medium`: Medium; `high`: High
* **Default:** `off`
* **Xbox 360:** Off
* **Cost:** Low. About 0.1 ms a frame at 4K on an RTX 4090.
* **Restart:** No

#### Exposure <a id="exposure-graphics-exposure"></a>

How much light the 3D picture gets, in stops as on a camera: 1 is twice the light, -1 half. White is not pushed past white. The menus and the HUD do not change. It works in Photo Mode too.

* **settings.ini:** `[graphics]` `exposure`
* **Values:** -2.0 to 2.0 (the menus step by 0.05)
* **Default:** `0.00`
* **Xbox 360:** 0.00
* **Cost:** Low. Less than 0.2 ms a frame at 4K on an RTX 4090, however many of the picture controls are used.
* **Restart:** No

#### Saturation <a id="saturation-graphics-saturation"></a>

How strong the colours of the 3D picture are: 0% is black and white, above 100% they are stronger than the game's. The menus and the HUD do not change.

* **settings.ini:** `[graphics]` `saturation`
* **Values:** 0% to 200% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** Low. Less than 0.2 ms a frame at 4K on an RTX 4090, however many of the picture controls are used.
* **Restart:** No

#### Colour Temperature <a id="colour-temperature-graphics-temperature"></a>

The tint of the 3D picture: below 0 cooler and bluer, above 0 warmer and more orange. The menus and the HUD do not change.

* **settings.ini:** `[graphics]` `temperature`
* **Values:** -100 to 100 (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** 0
* **Cost:** Low. Less than 0.2 ms a frame at 4K on an RTX 4090, however many of the picture controls are used.
* **Restart:** No

#### Gamma <a id="gamma-graphics-gamma"></a>

A curve over the final picture: above 1 the middle tones get lighter, below 1 darker, while black and white stay. Use it to see into dark scenes without washing out the rest.

* **settings.ini:** `[graphics]` `gamma`
* **Values:** 0.5 to 2.0
* **Default:** `1.00`
* **Xbox 360:** 1.00
* **Cost:** None
* **Restart:** No

#### Brightness <a id="brightness-graphics-brightness"></a>

Lifts or lowers the whole picture by the same amount. Raising it makes dark scenes easier to see but greys the blacks.

* **settings.ini:** `[graphics]` `brightness`
* **Values:** -0.2 to 0.2
* **Default:** `0.00`
* **Xbox 360:** 0.00
* **Cost:** None
* **Restart:** No

#### Contrast <a id="contrast-graphics-contrast"></a>

Spreads the picture's tones apart around mid grey (above 1) or brings them together (below 1).

* **settings.ini:** `[graphics]` `contrast`
* **Values:** 0.5 to 1.5
* **Default:** `1.00`
* **Xbox 360:** 1.00
* **Cost:** None
* **Restart:** No

### Effects

#### Depth of Field <a id="depth-of-field-effects-depth_of_field"></a>

Blurs what is out of focus. The game also lays a light blur over the whole picture (at least 30% of a blurred copy in the rooftop fight), and this setting covers that too. Lower it for a sharper picture.

* **settings.ini:** `[effects]` `depth_of_field`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Motion Blur <a id="motion-blur-effects-motion_blur"></a>

Smears the picture while the camera moves. Lower it if fast camera turns look smeared, or turn it off for the sharpest motion.

* **settings.ini:** `[effects]` `motion_blur`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Bloom <a id="bloom-effects-bloom"></a>

The glow around lights and bright surfaces, with its star streaks. It is a large part of the game's night-time look.

* **settings.ini:** `[effects]` `bloom`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Film Grain <a id="film-grain-effects-film_grain"></a>

The moving noise the game lays over the picture. Turn it down for a cleaner image.

* **settings.ini:** `[effects]` `film_grain`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Vignette <a id="vignette-effects-vignette"></a>

Darkens the edges of the picture. Turn it down for evenly bright corners, which also suits wide aspect ratios.

* **settings.ini:** `[effects]` `vignette`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Zoom Blur <a id="zoom-blur-effects-zoom_blur"></a>

Streaks towards the middle of the screen in fast moments, such as the dive over the city in the first cutscene.

* **settings.ini:** `[effects]` `zoom_blur`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Lens Distortion <a id="lens-distortion-effects-lens_distortion"></a>

Bends the picture as through a wide lens, in the moments the game uses it.

* **settings.ini:** `[effects]` `lens_distortion`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None. The game draws its effects either way.
* **Restart:** No

#### Colour Grading <a id="colour-grading-effects-colour_grading"></a>

The game's colour pass gives the picture a green tint and tones every colour down. Neutral leaves the tint out and keeps the game's exposure and contrast; Neutral Colour Strength decides whether the toning-down goes too.

* **settings.ini:** `[effects]` `colour_grading`
* **Values:** `original`: Original; `neutral`: Neutral (no tint)
* **Default:** `original`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Neutral Colour Strength <a id="neutral-colour-strength-effects-neutral_colour_strength"></a>

The game's grading also tones every colour down by about 40%. Full colour leaves that out as well, and some colours come out stronger than the game ever shows them (the city's lit windows turn lavender and blue). The game's colour strength keeps it, so only the green tint goes.

* **settings.ini:** `[effects]` `neutral_colour_strength`
* **Values:** `full`: Full colour; `game`: The game's colour strength
* **Default:** `full`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Colour Grading set to Neutral
* **Restart:** No

#### Ken's Afterimage <a id="kens-afterimage-effects-afterimage"></a>

The blue copies of Ken that his dash leaves behind. Original is the game's: six copies a thirtieth of a second apart, fading over a fifth of a second. Short fades them twice as fast; Long leaves them twice as far apart and fades them twice as slowly; Glow only leaves the trail out and keeps a blue tint on Ken while it lasts. It looks the same at every frame rate.

* **settings.ini:** `[effects]` `afterimage`
* **Values:** `original`: Original; `short`: Short; `long`: Long; `glow`: Glow only
* **Default:** `original`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

## Display

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Window Mode](#window-mode-display-window_mode) | `display.window_mode` | None | Not applicable (the console fills the TV) |
| [Window Size](#window-size-display-window_size) | `display.window_size` | None | Not applicable |
| [Internal Resolution](#internal-resolution-display-render_scale) | `display.render_scale` | Very high | 1280x720 |
| [Aspect Ratio](#aspect-ratio-display-aspect_ratio) | `display.aspect_ratio` | Low | 16:9 |
| [Wide Cutscenes](#wide-cutscenes-display-wide_cutscenes) | `display.wide_cutscenes` | None | Off (16:9) |
| [Frame Rate](#frame-rate-display-frame_rate) | `display.frame_rate` | High | 30 |
| [VSync](#vsync-display-vsync) | `display.vsync` | None | On |
| [Low Latency](#low-latency-display-low_latency) | `display.low_latency` | Low | Off (not in the Xbox 360 version) |
| [Prepare Shaders](#prepare-shaders-display-prepare_shaders) | `display.prepare_shaders` | Low | Off (not in the Xbox 360 version) |
| [Frame Generation](#frame-generation-display-frame_generation) | `display.frame_generation` | Medium | Off (not in the Xbox 360 version) |
| [Pictures per Frame](#pictures-per-frame-display-frame_generation_factor) | `display.frame_generation_factor` | Medium | Not applicable |
| [Show Frame Rate](#show-frame-rate-display-show_fps) | `display.show_fps` | None | Off |
| [HDR](#hdr-display-hdr) | `display.hdr` | Low | Off (the Xbox 360 version is SDR only) |
| [HDR Brightness](#hdr-brightness-display-hdr_paper_white) | `display.hdr_paper_white` | None | Not applicable |
| [HDR Peak Brightness](#hdr-peak-brightness-display-hdr_peak) | `display.hdr_peak` | None | Not applicable |
| [Colour Filter](#colour-filter-display-colour_filter) | `display.colour_filter` | None | Off (not in the Xbox 360 version) |
| [Colour Filter Strength](#colour-filter-strength-display-colour_filter_strength) | `display.colour_filter_strength` | None | Not applicable |
| [Menu Style](#menu-style-display-menu_style) | `display.menu_style` | None | Classic |
| [Text Font](#text-font-display-text_font) | `display.text_font` | None | Original |

### Window

#### Window Mode <a id="window-mode-display-window_mode"></a>

Windowed shows the game in a window you can move and resize. Borderless fullscreen covers the whole monitor without a frame, and other windows can still come to the front at once. Alt+Enter switches between the two while you play.

* **settings.ini:** `[display]` `window_mode`
* **Values:** `windowed`: Windowed; `borderless`: Borderless fullscreen
* **Default:** `windowed`
* **Xbox 360:** Not applicable (the console fills the TV)
* **Cost:** None
* **Restart:** No

#### Window Size <a id="window-size-display-window_size"></a>

The size of the picture inside the window, in pixels. Free lets you drag the window's edges or maximise it; the menus offer the sizes that fit your screen. In borderless fullscreen the picture always covers the monitor.

* **settings.ini:** `[display]` `window_size`
* **Values:** `free`: Free (drag the window's edges); or 640x360 to 16384x16384
* **Default:** `free`
* **Xbox 360:** Not applicable
* **Cost:** None. The window's size does not change what the game draws: that is the internal resolution.
* **Needs:** Window Mode set to Windowed
* **Restart:** No

### Resolution

#### Internal Resolution <a id="internal-resolution-display-render_scale"></a>

The size the game draws at, before the picture is scaled to the window. Larger is sharper and steadier, and above the window's size the picture is supersampled; smaller runs faster. Automatic uses your monitor's resolution, and 1280x720 is the Xbox 360's. The sizes are 16:9: with a wider aspect ratio the picture is as much wider (2560x1080 for 1920x1080 at 21:9), with a narrower one as much taller.

* **settings.ini:** `[display]` `render_scale`
* **Values:** `auto`: Automatic (your monitor's); or 640x360 to 5120x2880
* **Default:** `auto`
* **Xbox 360:** 1280x720
* **Cost:** Very high. The biggest single cost. The whole frame without anti-aliasing: 0.89 ms at 1920x1080, 1.11 ms at 2560x1440 and 1.92 ms at 3840x2160 in one scene of the rooftop fight.
* **Restart:** No

#### Aspect Ratio <a id="aspect-ratio-display-aspect_ratio"></a>

The shape of the picture. A wider one sees more to the sides, a narrower one more above and below. The menus and the movies stay 16:9 in the middle, and the HUD moves out to the picture's corners (HUD Placement can keep it in the middle). Automatic takes the window's shape, or the monitor's in borderless fullscreen.

* **settings.ini:** `[display]` `aspect_ratio`
* **Values:** `16:9`: 16:9 (Xbox 360); `auto`: Automatic (the window's shape); `16:10`; `21:9`: 21:9 (2560x1080, 5120x2160); `3440x1440`: 21:9 (3440x1440); `32:9`
* **Default:** `16:9`
* **Xbox 360:** 16:9
* **Cost:** Low. Not measured. A wider picture has more pixels at the same height and shows more of the scene.
* **Restart:** No

#### Wide Cutscenes <a id="wide-cutscenes-display-wide_cutscenes"></a>

The cutscenes were framed for 16:9. Off shows them as they were framed, with black bars at the sides (or above and below). On lets them fill the wider picture too, which shows more of each shot than its makers planned.

* **settings.ini:** `[display]` `wide_cutscenes`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off (16:9)
* **Cost:** None
* **Needs:** An aspect ratio other than 16:9
* **Restart:** No

### Frame rate and smoothness

#### Frame Rate <a id="frame-rate-display-frame_rate"></a>

How many frames a second the game runs. 30 is the Xbox 360's, the game as it was made. Above it, every system of the game follows real time: the camera, the characters and their animation, Havok's physics, the effects, the QTEs and the cutscenes. This has been checked up to the first mission's rooftop fight, so higher rates are experimental: a later part of the game may still run too fast or too slow.

* **settings.ini:** `[display]` `frame_rate`
* **Values:** `30`: 30 (Xbox 360); `60`; `120`; `144`; `165`; `240`; `unlimited`: Unlimited (up to 500)
* **Default:** `30`
* **Xbox 360:** 30
* **Cost:** High. Every frame is drawn in full, so each step up asks more of the processor and the graphics card in step with it. settings.ini also takes any rate from 30 to 500.
* **Restart:** No

#### VSync <a id="vsync-display-vsync"></a>

Waits for the monitor's refresh before showing each frame, so the picture never tears. At a frame rate above the monitor's refresh rate the game waits for the monitor. Off shows each frame at once, with tearing where Windows allows it. With frame generation on, VSync holds the game to the monitor's rate divided by the pictures shown for each drawn (half at x2).

* **settings.ini:** `[display]` `vsync`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** On
* **Cost:** None
* **Restart:** No

#### Low Latency <a id="low-latency-display-low_latency"></a>

The game normally starts each frame, and reads the controller for it, earlier than it needs to. On, each frame starts as late as it can without slowing the game down, so your presses show sooner. Measured with VSync off, a frame was finished about 50 ms sooner after its controller read at 30 frames a second, about 20 ms at 60 and 7 ms at 120. At Unlimited there is little or no difference.

* **settings.ini:** `[display]` `low_latency`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. The frame rate stayed the same at 30 and 60; one test at 120 ran 1.6% slower.
* **Restart:** No

#### Prepare Shaders <a id="prepare-shaders-display-prepare_shaders"></a>

The first time the game draws something new, the graphics driver has to prepare a shader for it, and the game can stop for a moment: a stutter. On, PLAY first prepares the shaders the game uses (a bar shows how far it is; Skip starts the game at once), and the game notes any new ones it meets, so that they are ready the next time. This takes a while only the first time, and after a graphics driver update or a change of graphics settings; otherwise the game starts as quickly as before. Off: each shader is prepared the first time it is needed.

* **settings.ini:** `[display]` `prepare_shaders`
* **Values:** `false`: Off; `true`: On
* **Default:** `true`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Low. Only before the game starts: 2 s the first time on an RTX 4090, 14 s with all ray tracing on (longer on slower PCs and after a driver update); otherwise nothing.
* **Restart:** No

#### Frame Generation <a id="frame-generation-display-frame_generation"></a>

Shows a picture worked out between each two the game draws, so movement looks smoother: twice the pictures, or up to six times with NVIDIA's on an RTX 50 series. The game itself does not run faster, and a press shows a little later, because each real picture waits for the generated one before it. It works best where the game already manages about 60 frames a second and the monitor can show twice as many; lower down, very fast movement can show a faint double along outlines. The menus and the movies are shown as they are; NVIDIA's takes a few seconds to start and generates only while the game's window is in front.

* **settings.ini:** `[display]` `frame_generation`
* **Values:** `off`: Off; `fsr`: AMD FSR; `dlss`: NVIDIA DLSS
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** Medium. Each real frame takes longer: with AMD's 3 to 4 ms at a 3840x2160 output (the generation itself 1.6 ms; 0.45 ms at 1920x1080), with NVIDIA's 2.3 to 4.1 ms. At 4K with TAA, NVIDIA's went from 78 real frames a second to 59 real and about 120 shown.
* **Needs:** AMD FSR: any graphics card, and its files next to the game. NVIDIA DLSS: a GeForce RTX 40 series or newer, Windows 10 (20H1) or newer with hardware-accelerated GPU scheduling on, and its files next to the game.
* **Restart:** No

#### Pictures per Frame <a id="pictures-per-frame-display-frame_generation_factor"></a>

How many pictures are shown for each one the game draws: x2 adds one generated picture, x6 five. The menu offers only what your graphics card can do; other cards show x2. The more generated pictures, the longer an error in one stays on screen, so keep at least 60 real frames a second: no higher than your monitor's refresh rate divided by 60. x3 to x6 have not been tested yet.

* **settings.ini:** `[display]` `frame_generation_factor`
* **Values:** `2`: x2; `3`: x3; `4`: x4; `5`: x5; `6`: x6
* **Default:** `2`
* **Xbox 360:** Not applicable
* **Cost:** Medium. NVIDIA's own figures at 4K: x2 2.8 ms on an RTX 4090; x2 1.7 ms and x4 3.3 ms on an RTX 5090.
* **Needs:** Frame Generation set to NVIDIA DLSS; x3 to x6 need a GeForce RTX 50 series
* **Restart:** No

#### Show Frame Rate <a id="show-frame-rate-display-show_fps"></a>

Shows the frame rate in the corner of the screen with a graph of the frame times. Detailed adds the 1% low (99% of the frames come at least that fast, so it shows how smooth the game runs), the graphics card's time for a frame, its memory, the size the 3D scene is drawn at, and what keeps the frame rate from going higher.

* **settings.ini:** `[display]` `show_fps`
* **Values:** `false`: Off; `true`: On; `detailed`: Detailed
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

### HDR

#### HDR <a id="hdr-display-hdr"></a>

Lamps, lit windows, fire, sparks and their glow, which the game draws brighter than white but the Xbox 360 clipped to flat white, shine brighter, up to your monitor's peak. The rest of the picture keeps the original's colours at the paper white's brightness, so nothing else looks different. If Windows' HDR is off for the monitor, the picture stays SDR and the menu says so.

* **settings.ini:** `[display]` `hdr`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off (the Xbox 360 version is SDR only)
* **Cost:** Low. Not measured on its own; in a test at a high resolution the frame pacing was the same with it on and off.
* **Needs:** An HDR monitor, with Use HDR turned on in Windows' display settings
* **Restart:** No

#### HDR Brightness <a id="hdr-brightness-display-hdr_paper_white"></a>

How bright the game's white is in HDR: the HUD, the menus and all of the picture except its highlights. About 200 nits suits a lit room; lower it when you play in the dark.

* **settings.ini:** `[display]` `hdr_paper_white`
* **Values:** 80 nits to 500 nits
* **Default:** `200`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** HDR on
* **Restart:** No

#### HDR Peak Brightness <a id="hdr-peak-brightness-display-hdr_peak"></a>

The brightest the highlights get. The monitor's own peak, as it tells Windows, is right for most monitors; lower it if highlights look harsh.

* **settings.ini:** `[display]` `hdr_peak`
* **Values:** `auto`: The monitor's own; or 400 nits to 10000 nits
* **Default:** `auto`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** HDR on
* **Restart:** No

### Colour vision

#### Colour Filter <a id="colour-filter-display-colour_filter"></a>

For colour vision deficiency: the colours it confuses are moved apart. With protanopia and deuteranopia, reds and greens become easier to tell apart; with tritanopia, blues and greens, and yellows and pinks. It covers the whole picture, HUD included. Comparing with the original (F2) leaves it on.

* **settings.ini:** `[display]` `colour_filter`
* **Values:** `off`: Off; `protanopia`: Protanopia (red-blind); `deuteranopia`: Deuteranopia (green-blind); `tritanopia`: Tritanopia (blue-blind)
* **Default:** `off`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** None. The frame time was unchanged in tests.
* **Restart:** No

#### Colour Filter Strength <a id="colour-filter-strength-display-colour_filter_strength"></a>

How much of the colour difference the filter moves. Lower it if the colours look too strong.

* **settings.ini:** `[display]` `colour_filter_strength`
* **Values:** 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** A colour filter chosen
* **Restart:** No

### Menus

#### Menu Style <a id="menu-style-display-menu_style"></a>

The look of the game's own menus: the title screen, the pause menu, Options and PC Settings. Classic is the game's look as it was; Refined keeps its green with a cleaner focus bar, softer scan lines and a darker backdrop. Glass (blue), Crimson (red), Minimal (white), Jade and Launcher (as this launcher) are new looks. A change shows the next time a menu opens.

* **settings.ini:** `[display]` `menu_style`
* **Values:** `classic`: Classic; `refined`: Refined; `glass`: Glass; `crimson`: Crimson; `minimal`: Minimal; `jade`: Jade; `launcher`: Launcher
* **Default:** `refined`
* **Xbox 360:** Classic
* **Cost:** None
* **Restart:** No

#### Text Font <a id="text-font-display-text_font"></a>

The font of the game's menus, captions and subtitles. The box below shows how it looks. Japanese, Korean and Chinese keep the game's own letters, and where a font has no Polish or Russian ones, Brush stands in.

* **settings.ini:** `[display]` `text_font`
* **Values:** `original`: Original; `brush`: Brush; `modern`: Modern; `plain`: Plain; `poster`: Poster; `cyber`: Cyber; `elegant`: Elegant; `manga`: Manga; `arcade`: Arcade
* **Default:** `brush`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** Yes, the next start

## Audio

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Volume](#volume-audio-volume) | `audio.volume` | None | 50% (the game's own level) |
| [Music](#music-audio-music) | `audio.music` | None | 100% |
| [Sound Effects](#sound-effects-audio-effects) | `audio.effects` | None | 100% |
| [Ambience](#ambience-audio-ambience) | `audio.ambience` | None | 100% |
| [Dialogue](#dialogue-audio-dialogue) | `audio.dialogue` | None | 100% |
| [Movies](#movies-audio-cinematics) | `audio.cinematics` | None | 100% |
| [Button Prompts](#button-prompts-audio-prompts) | `audio.prompts` | None | 100% |
| [Menus](#menus-audio-menus) | `audio.menus` | None | 100% |
| [Achievements](#achievements-audio-achievements) | `audio.achievements` | None | The console's own sound |
| [Speakers](#speakers-audio-speakers) | `audio.speakers` | None | 5.1, as the console mixes it |
| [Dynamic Range](#dynamic-range-audio-dynamic_range) | `audio.dynamic_range` | None | Wide |
| [Centre Channel](#centre-channel-audio-centre_level) | `audio.centre_level` | None | 0 dB |

### Volume

#### Volume <a id="volume-audio-volume"></a>

Everything the game plays: music, voices and sound effects. 50% is the level the game always had (it mixes loud); 100% doubles it. It applies at once.

* **settings.ini:** `[audio]` `volume`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `50`
* **Xbox 360:** 50% (the game's own level)
* **Cost:** None
* **Restart:** No

### Each kind of sound

#### Music <a id="music-audio-music"></a>

The music, at the game's own Music Volume times this.

* **settings.ini:** `[audio]` `music`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Sound Effects <a id="sound-effects-audio-effects"></a>

The fighting, the enemies, the world and Ken's moves: the game's SFX Volume, less the ambience, the button prompts and the menus, which have their own.

* **settings.ini:** `[audio]` `effects`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Ambience <a id="ambience-audio-ambience"></a>

The world's sound loops: wind, rain, machines, places. They follow the game's SFX Volume too.

* **settings.ini:** `[audio]` `ambience`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Dialogue <a id="dialogue-audio-dialogue"></a>

The lines in the cutscenes and over the radio, and Ken's shouts: what the game's Voice Volume covers. The enemies' shouts are sound effects.

* **settings.ini:** `[audio]` `dialogue`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Movies <a id="movies-audio-cinematics"></a>

The pre-rendered movies, which the game plays at its Music Volume. The cutscenes made in the game are music, dialogue and effects, and follow those. A change during a movie applies from the next one.

* **settings.ini:** `[audio]` `cinematics`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Button Prompts <a id="button-prompts-audio-prompts"></a>

The sounds of the button prompts: the QTEs' and Ken's own. They follow the game's SFX Volume too.

* **settings.ini:** `[audio]` `prompts`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Menus <a id="menus-audio-menus"></a>

The menus' sounds: moving, choosing, going back, the pause. They follow the game's SFX Volume too.

* **settings.ini:** `[audio]` `menus`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Achievements <a id="achievements-audio-achievements"></a>

The chime when an achievement unlocks, at the Volume times this. Off for none; the achievement's card still shows at the top of the screen.

* **settings.ini:** `[audio]` `achievements`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** The console's own sound
* **Cost:** None
* **Restart:** No

### Output

#### Speakers <a id="speakers-audio-speakers"></a>

The game mixes its sound for 5.1 speakers, with the dialogue on the centre. Automatic hands that to Windows, which fits it to your device. Stereo folds it to two speakers here, for a device set to 5.1 or 7.1 that really has two (a TV, say). Headphones folds it to two ears, each of the game's speakers heard from where it would stand. 7.1 puts the game's surround channels on both the side and the back speakers.

* **settings.ini:** `[audio]` `speakers`
* **Values:** `automatic`: Automatic (as Windows is set up); `stereo`: Stereo; `headphones`: Headphones; `7.1`: 7.1 surround
* **Default:** `automatic`
* **Xbox 360:** 5.1, as the console mixes it
* **Cost:** None
* **Restart:** No

#### Dynamic Range <a id="dynamic-range-audio-dynamic_range"></a>

How far apart the quiet and the loud parts are. Standard brings the quiet parts up and the loud ones down a little (a range of about 13 dB instead of 20). Night narrows it much more (about 6 dB) and raises the centre 3 dB, so dialogue stays clear and explosions stay polite when you play quietly.

* **settings.ini:** `[audio]` `dynamic_range`
* **Values:** `wide`: Wide (as the game mixes it); `standard`: Standard; `night`: Night
* **Default:** `wide`
* **Xbox 360:** Wide
* **Cost:** None
* **Restart:** No

#### Centre Channel <a id="centre-channel-audio-centre_level"></a>

The level of the centre channel, where the game puts its dialogue and some sounds in front of you. Raise it if the voices are hard to hear over the music and the fighting.

* **settings.ini:** `[audio]` `centre_level`
* **Values:** -12 dB to 12 dB (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** 0 dB
* **Cost:** None
* **Restart:** No

## Controls

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Invert Camera Left and Right](#invert-camera-left-and-right-controls-invert_camera_x) | `controls.invert_camera_x` | None | Off |
| [Invert Camera Up and Down](#invert-camera-up-and-down-controls-invert_camera_y) | `controls.invert_camera_y` | None | Off |
| [Left Stick Deadzone](#left-stick-deadzone-controls-left_stick_deadzone) | `controls.left_stick_deadzone` | None | The game's own |
| [Right Stick Deadzone](#right-stick-deadzone-controls-right_stick_deadzone) | `controls.right_stick_deadzone` | None | The game's own |
| [Left Trigger Deadzone](#left-trigger-deadzone-controls-left_trigger_deadzone) | `controls.left_trigger_deadzone` | None | Off |
| [Right Trigger Deadzone](#right-trigger-deadzone-controls-right_trigger_deadzone) | `controls.right_trigger_deadzone` | None | Off |
| [Vibration](#vibration-controls-vibration) | `controls.vibration` | None | 100% |
| [Swap the Sticks](#swap-the-sticks-controls-swap_sticks) | `controls.swap_sticks` | None | Off |
| [Toggle LT (Block)](#toggle-lt-block-controls-toggle_lt) | `controls.toggle_lt` | None | Off |
| [Toggle RT (Dash)](#toggle-rt-dash-controls-toggle_rt) | `controls.toggle_rt` | None | Off |
| [Toggle LB (Ninja Vision)](#toggle-lb-ninja-vision-controls-toggle_lb) | `controls.toggle_lb` | None | Off |
| [Toggle RB (Change Ninjutsu)](#toggle-rb-change-ninjutsu-controls-toggle_rb) | `controls.toggle_rb` | None | Off |
| [Checkpoint Saves](#checkpoint-saves-controls-checkpoint_saves) | `controls.checkpoint_saves` | None | Off (not in the Xbox 360 version) |
| [Boss Fights](#boss-fights-controls-boss_fights) | `controls.boss_fights` | None | Off (not in the Xbox 360 version) |
| [Photo Mode](#photo-mode-controls-photo_mode) | `controls.photo_mode` | None | Off (not in the Xbox 360 version) |
| [Button Prompts](#button-prompts-controls-button_icons) | `controls.button_icons` | None | Xbox |
| [A (Jump)](#a-jump-controls-button_a) | `controls.button_a` | None | A |
| [B (Ninjutsu)](#b-ninjutsu-controls-button_b) | `controls.button_b` | None | B |
| [X (Normal Attack)](#x-normal-attack-controls-button_x) | `controls.button_x` | None | X |
| [Y (Ranged Attack)](#y-ranged-attack-controls-button_y) | `controls.button_y` | None | Y |
| [LB (Ninja Vision)](#lb-ninja-vision-controls-button_lb) | `controls.button_lb` | None | LB |
| [RB (Change Ninjutsu)](#rb-change-ninjutsu-controls-button_rb) | `controls.button_rb` | None | RB |
| [LT (Block)](#lt-block-controls-button_lt) | `controls.button_lt` | None | LT |
| [RT (Dash)](#rt-dash-controls-button_rt) | `controls.button_rt` | None | RT |
| [Left Stick Click](#left-stick-click-controls-button_ls) | `controls.button_ls` | None | Left stick click |
| [Right Stick Click](#right-stick-click-controls-button_rs) | `controls.button_rs` | None | Right stick click |
| [Back (Inventory)](#back-inventory-controls-button_back) | `controls.button_back` | None | Back |
| [Start (Pause)](#start-pause-controls-button_start) | `controls.button_start` | None | Start |
| [D-pad Up](#d-pad-up-controls-button_dpad_up) | `controls.button_dpad_up` | None | D-pad up |
| [D-pad Down](#d-pad-down-controls-button_dpad_down) | `controls.button_dpad_down` | None | D-pad down |
| [D-pad Left](#d-pad-left-controls-button_dpad_left) | `controls.button_dpad_left` | None | D-pad left |
| [D-pad Right](#d-pad-right-controls-button_dpad_right) | `controls.button_dpad_right` | None | D-pad right |
| [Keyboard and Mouse](#keyboard-and-mouse-keyboard-enabled) | `keyboard.enabled` | None | Not applicable (a controller only) |
| [Mouse Sensitivity](#mouse-sensitivity-keyboard-mouse_sensitivity) | `keyboard.mouse_sensitivity` | None | Not applicable |
| [Invert Mouse Up and Down](#invert-mouse-up-and-down-keyboard-invert_mouse_y) | `keyboard.invert_mouse_y` | None | Not applicable |
| [Key for A (Jump)](#key-for-a-jump-keyboard-a) | `keyboard.a` | None | Not applicable |
| [Key for B (Ninjutsu)](#key-for-b-ninjutsu-keyboard-b) | `keyboard.b` | None | Not applicable |
| [Key for X (Normal Attack)](#key-for-x-normal-attack-keyboard-x) | `keyboard.x` | None | Not applicable |
| [Key for Y (Ranged Attack)](#key-for-y-ranged-attack-keyboard-y) | `keyboard.y` | None | Not applicable |
| [Key for LB (Ninja Vision)](#key-for-lb-ninja-vision-keyboard-lb) | `keyboard.lb` | None | Not applicable |
| [Key for RB (Change Ninjutsu)](#key-for-rb-change-ninjutsu-keyboard-rb) | `keyboard.rb` | None | Not applicable |
| [Key for LT (Block)](#key-for-lt-block-keyboard-lt) | `keyboard.lt` | None | Not applicable |
| [Key for RT (Dash)](#key-for-rt-dash-keyboard-rt) | `keyboard.rt` | None | Not applicable |
| [Key for Left Stick Click](#key-for-left-stick-click-keyboard-ls) | `keyboard.ls` | None | Not applicable |
| [Key for Right Stick Click](#key-for-right-stick-click-keyboard-rs) | `keyboard.rs` | None | Not applicable |
| [Key for Back (Inventory)](#key-for-back-inventory-keyboard-back) | `keyboard.back` | None | Not applicable |
| [Key for Start (Pause)](#key-for-start-pause-keyboard-start) | `keyboard.start` | None | Not applicable |
| [Key for D-pad Up](#key-for-d-pad-up-keyboard-dpad_up) | `keyboard.dpad_up` | None | Not applicable |
| [Key for D-pad Down](#key-for-d-pad-down-keyboard-dpad_down) | `keyboard.dpad_down` | None | Not applicable |
| [Key for D-pad Left](#key-for-d-pad-left-keyboard-dpad_left) | `keyboard.dpad_left` | None | Not applicable |
| [Key for D-pad Right](#key-for-d-pad-right-keyboard-dpad_right) | `keyboard.dpad_right` | None | Not applicable |
| [Move Forward](#move-forward-keyboard-move_forward) | `keyboard.move_forward` | None | Not applicable |
| [Move Back](#move-back-keyboard-move_back) | `keyboard.move_back` | None | Not applicable |
| [Move Left](#move-left-keyboard-move_left) | `keyboard.move_left` | None | Not applicable |
| [Move Right](#move-right-keyboard-move_right) | `keyboard.move_right` | None | Not applicable |
| [Walk (Hold)](#walk-hold-keyboard-walk) | `keyboard.walk` | None | Not applicable |
| [Camera Up](#camera-up-keyboard-camera_up) | `keyboard.camera_up` | None | Not applicable |
| [Camera Down](#camera-down-keyboard-camera_down) | `keyboard.camera_down` | None | Not applicable |
| [Camera Left](#camera-left-keyboard-camera_left) | `keyboard.camera_left` | None | Not applicable |
| [Camera Right](#camera-right-keyboard-camera_right) | `keyboard.camera_right` | None | Not applicable |

### Camera

#### Invert Camera Left and Right <a id="invert-camera-left-and-right-controls-invert_camera_x"></a>

Reverses the right stick's left and right, on every controller. The mouse follows it too.

* **settings.ini:** `[controls]` `invert_camera_x`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Invert Camera Up and Down <a id="invert-camera-up-and-down-controls-invert_camera_y"></a>

Reverses the right stick's up and down, on every controller. The mouse follows it too.

* **settings.ini:** `[controls]` `invert_camera_y`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

### Sticks and vibration

#### Left Stick Deadzone <a id="left-stick-deadzone-controls-left_stick_deadzone"></a>

How far the left stick moves before the game notices, on top of the game's own deadzone. Raise it if Ken walks by himself with the stick let go.

* **settings.ini:** `[controls]` `left_stick_deadzone`
* **Values:** `0`: The game's own; or 0% to 50% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** The game's own
* **Cost:** None
* **Restart:** No

#### Right Stick Deadzone <a id="right-stick-deadzone-controls-right_stick_deadzone"></a>

How far the right stick moves before the game notices, on top of the game's own deadzone. Raise it if the camera drifts with the stick let go.

* **settings.ini:** `[controls]` `right_stick_deadzone`
* **Values:** `0`: The game's own; or 0% to 50% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** The game's own
* **Cost:** None
* **Restart:** No

#### Left Trigger Deadzone <a id="left-trigger-deadzone-controls-left_trigger_deadzone"></a>

How far the left trigger (LT) is pulled before the game notices. Raise it if Ken blocks by himself with the trigger let go, as with a worn controller.

* **settings.ini:** `[controls]` `left_trigger_deadzone`
* **Values:** `0`: Off; or 0% to 50% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Right Trigger Deadzone <a id="right-trigger-deadzone-controls-right_trigger_deadzone"></a>

How far the right trigger (RT) is pulled before the game notices. Raise it if Ken dashes by himself with the trigger let go, as with a worn controller.

* **settings.ini:** `[controls]` `right_trigger_deadzone`
* **Values:** `0`: Off; or 0% to 50% (the menus step by 1)
* **Default:** `0`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Vibration <a id="vibration-controls-vibration"></a>

How strongly the controller rumbles, as a share of the game's own rumble. 0 turns it off.

* **settings.ini:** `[controls]` `vibration`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Swap the Sticks <a id="swap-the-sticks-controls-swap_sticks"></a>

The left stick turns the camera and the right one moves Ken. The deadzones stay with the sticks themselves, the camera's inversion with the camera.

* **settings.ini:** `[controls]` `swap_sticks`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

### Toggle instead of hold

#### Toggle LT (Block) <a id="toggle-lt-block-controls-toggle_lt"></a>

A press of LT holds it down for the game until the next press, so you can block without holding the trigger. The game's other controller layouts move Block to RB or LB: choose the button that has it there.

* **settings.ini:** `[controls]` `toggle_lt`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Toggle RT (Dash) <a id="toggle-rt-dash-controls-toggle_rt"></a>

A press of RT holds it down for the game until the next press, for the long dash with the left stick. The game's other controller layouts move Dash to LT.

* **settings.ini:** `[controls]` `toggle_rt`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Toggle LB (Ninja Vision) <a id="toggle-lb-ninja-vision-controls-toggle_lb"></a>

A press of LB holds it down for the game until the next press. Use it when one of the game's other controller layouts puts Block on LB.

* **settings.ini:** `[controls]` `toggle_lb`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### Toggle RB (Change Ninjutsu) <a id="toggle-rb-change-ninjutsu-controls-toggle_rb"></a>

A press of RB holds it down for the game until the next press. Use it when one of the game's other controller layouts puts Block on RB.

* **settings.ini:** `[controls]` `toggle_rb`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

### Checkpoints

#### Checkpoint Saves <a id="checkpoint-saves-controls-checkpoint_saves"></a>

Keeps every checkpoint you reach. If you stop in the middle of a mission, the game asks whether you want to go on from there when you start that mission again. F5, or Save my place in the F1 menu, keeps your last checkpoint as a second choice of your own. Your normal save is not changed, and a finished mission's checkpoints are removed.

* **settings.ini:** `[controls]` `checkpoint_saves`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** None
* **Restart:** No

### Boss fights

#### Boss Fights <a id="boss-fights-controls-boss_fights"></a>

When you start a mission you have finished, the game asks whether you want to play it or fight one of its bosses again. You fight with your own weapons and upgrades, and your best time for each boss is kept. Nothing in the fight changes your save, your ranks or your achievements.

* **settings.ini:** `[controls]` `boss_fights`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** None
* **Restart:** No

### Photo mode

#### Photo Mode <a id="photo-mode-controls-photo_mode"></a>

F3, or both sticks clicked together, holds the game still in play or in a cutscene, hides the HUD and lets you fly the camera around, blur the background, hide characters, add a filter and take screenshots. Press it again to go on. Off frees both for other uses.

* **settings.ini:** `[controls]` `photo_mode`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** None
* **Restart:** No

### Button prompts

#### Button Prompts <a id="button-prompts-controls-button_icons"></a>

Chooses which buttons the game's prompts, tutorials and menus show. Automatic shows PlayStation buttons (cross, circle, square, triangle, L1, R2 and so on) while a DualShock 4 or DualSense is connected, and Xbox buttons otherwise. Choose PlayStation yourself if your PlayStation controller is set up to look like an Xbox controller to Windows. The prompts also follow your remapping: each shows the button of yours that does it. The controller pictures in the game's Options menu stay as they were.

* **settings.ini:** `[controls]` `button_icons`
* **Values:** `auto`: Automatic; `xbox`: Xbox; `playstation`: PlayStation
* **Default:** `auto`
* **Xbox 360:** Xbox
* **Cost:** None
* **Restart:** No

### Controller buttons

#### A (Jump) <a id="a-jump-controls-button_a"></a>

Which of your controller's buttons presses the game's A: jump, and confirm in menus. The game's button that had the one you choose takes this one's old button, so every action keeps one.

* **settings.ini:** `[controls]` `button_a`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `a`
* **Xbox 360:** A
* **Cost:** None
* **Restart:** No

#### B (Ninjutsu) <a id="b-ninjutsu-controls-button_b"></a>

Which of your controller's buttons presses the game's B: Ninjutsu, and back in menus. The game's own prompts still show B.

* **settings.ini:** `[controls]` `button_b`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `b`
* **Xbox 360:** B
* **Cost:** None
* **Restart:** No

#### X (Normal Attack) <a id="x-normal-attack-controls-button_x"></a>

Which of your controller's buttons presses the game's X: the normal attack. The game's own prompts still show X.

* **settings.ini:** `[controls]` `button_x`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `x`
* **Xbox 360:** X
* **Cost:** None
* **Restart:** No

#### Y (Ranged Attack) <a id="y-ranged-attack-controls-button_y"></a>

Which of your controller's buttons presses the game's Y: the ranged attack. The game's own prompts still show Y.

* **settings.ini:** `[controls]` `button_y`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `y`
* **Xbox 360:** Y
* **Cost:** None
* **Restart:** No

#### LB (Ninja Vision) <a id="lb-ninja-vision-controls-button_lb"></a>

Which of your controller's buttons presses the game's LB: Ninja Vision. The game's own prompts still show LB.

* **settings.ini:** `[controls]` `button_lb`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `lb`
* **Xbox 360:** LB
* **Cost:** None
* **Restart:** No

#### RB (Change Ninjutsu) <a id="rb-change-ninjutsu-controls-button_rb"></a>

Which of your controller's buttons presses the game's RB: changing Ninjutsu. The game's own prompts still show RB.

* **settings.ini:** `[controls]` `button_rb`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `rb`
* **Xbox 360:** RB
* **Cost:** None
* **Restart:** No

#### LT (Block) <a id="lt-block-controls-button_lt"></a>

Which of your controller's buttons presses the game's LT: block. A button standing in for a trigger pulls it all the way.

* **settings.ini:** `[controls]` `button_lt`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `lt`
* **Xbox 360:** LT
* **Cost:** None
* **Restart:** No

#### RT (Dash) <a id="rt-dash-controls-button_rt"></a>

Which of your controller's buttons presses the game's RT: dash. A button standing in for a trigger pulls it all the way.

* **settings.ini:** `[controls]` `button_rt`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `rt`
* **Xbox 360:** RT
* **Cost:** None
* **Restart:** No

#### Left Stick Click <a id="left-stick-click-controls-button_ls"></a>

Which of your controller's buttons presses the game's left stick click.

* **settings.ini:** `[controls]` `button_ls`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `ls`
* **Xbox 360:** Left stick click
* **Cost:** None
* **Restart:** No

#### Right Stick Click <a id="right-stick-click-controls-button_rs"></a>

Which of your controller's buttons presses the game's right stick click.

* **settings.ini:** `[controls]` `button_rs`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `rs`
* **Xbox 360:** Right stick click
* **Cost:** None
* **Restart:** No

#### Back (Inventory) <a id="back-inventory-controls-button_back"></a>

Which of your controller's buttons presses the game's Back: the inventory. Back + Start on your controller always opens the settings menu, whatever is bound here.

* **settings.ini:** `[controls]` `button_back`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `back`
* **Xbox 360:** Back
* **Cost:** None
* **Restart:** No

#### Start (Pause) <a id="start-pause-controls-button_start"></a>

Which of your controller's buttons presses the game's Start: pause. Back + Start on your controller always opens the settings menu, whatever is bound here.

* **settings.ini:** `[controls]` `button_start`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `start`
* **Xbox 360:** Start
* **Cost:** None
* **Restart:** No

#### D-pad Up <a id="d-pad-up-controls-button_dpad_up"></a>

Which of your controller's buttons presses the game's D-pad up.

* **settings.ini:** `[controls]` `button_dpad_up`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `dpad_up`
* **Xbox 360:** D-pad up
* **Cost:** None
* **Restart:** No

#### D-pad Down <a id="d-pad-down-controls-button_dpad_down"></a>

Which of your controller's buttons presses the game's D-pad down.

* **settings.ini:** `[controls]` `button_dpad_down`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `dpad_down`
* **Xbox 360:** D-pad down
* **Cost:** None
* **Restart:** No

#### D-pad Left <a id="d-pad-left-controls-button_dpad_left"></a>

Which of your controller's buttons presses the game's D-pad left.

* **settings.ini:** `[controls]` `button_dpad_left`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `dpad_left`
* **Xbox 360:** D-pad left
* **Cost:** None
* **Restart:** No

#### D-pad Right <a id="d-pad-right-controls-button_dpad_right"></a>

Which of your controller's buttons presses the game's D-pad right.

* **settings.ini:** `[controls]` `button_dpad_right`
* **Values:** any of the controller's buttons, or none ([Controller buttons](#controller-buttons))
* **Default:** `dpad_right`
* **Xbox 360:** D-pad right
* **Cost:** None
* **Restart:** No

### Keyboard and mouse

#### Keyboard and Mouse <a id="keyboard-and-mouse-keyboard-enabled"></a>

Plays as player 1's controller from the keyboard and mouse, with a controller plugged in or not; both work at once. Click into the game or press a key in it to let the mouse turn the camera: the pointer then stays in the window until the menu opens or another window comes to the front.

* **settings.ini:** `[keyboard]` `enabled`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Not applicable (a controller only)
* **Cost:** None
* **Restart:** No

#### Mouse Sensitivity <a id="mouse-sensitivity-keyboard-mouse_sensitivity"></a>

How far the camera turns for a move of the mouse (at 100%, a twentieth of a degree for each of the mouse's counts). The game turns its camera at most about 90 degrees a second, easing into and out of each turn, so a fast flick takes a moment to catch up; the camera still ends up where the mouse sent it.

* **settings.ini:** `[keyboard]` `mouse_sensitivity`
* **Values:** 10% to 400% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Invert Mouse Up and Down <a id="invert-mouse-up-and-down-keyboard-invert_mouse_y"></a>

Reverses the mouse's up and down, on top of the camera's own inversion.

* **settings.ini:** `[keyboard]` `invert_mouse_y`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

### Keyboard keys

#### Key for A (Jump) <a id="key-for-a-jump-keyboard-a"></a>

Up to two keys or mouse buttons that press the controller's A: jump, and confirm in menus.

* **settings.ini:** `[keyboard]` `a`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `space, enter`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for B (Ninjutsu) <a id="key-for-b-ninjutsu-keyboard-b"></a>

Up to two keys or mouse buttons that press the controller's B: Ninjutsu, and back in menus.

* **settings.ini:** `[keyboard]` `b`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `e, backspace`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for X (Normal Attack) <a id="key-for-x-normal-attack-keyboard-x"></a>

Up to two keys or mouse buttons that press the controller's X: the normal attack.

* **settings.ini:** `[keyboard]` `x`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `mouse_left, j`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for Y (Ranged Attack) <a id="key-for-y-ranged-attack-keyboard-y"></a>

Up to two keys or mouse buttons that press the controller's Y: the ranged attack.

* **settings.ini:** `[keyboard]` `y`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `mouse_right, k`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for LB (Ninja Vision) <a id="key-for-lb-ninja-vision-keyboard-lb"></a>

Up to two keys or mouse buttons that press the controller's LB: Ninja Vision.

* **settings.ini:** `[keyboard]` `lb`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `q`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for RB (Change Ninjutsu) <a id="key-for-rb-change-ninjutsu-keyboard-rb"></a>

Up to two keys or mouse buttons that press the controller's RB: changing Ninjutsu.

* **settings.ini:** `[keyboard]` `rb`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `r`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for LT (Block) <a id="key-for-lt-block-keyboard-lt"></a>

Up to two keys or mouse buttons that press the controller's LT: block.

* **settings.ini:** `[keyboard]` `lt`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `f`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for RT (Dash) <a id="key-for-rt-dash-keyboard-rt"></a>

Up to two keys or mouse buttons that press the controller's RT: dash.

* **settings.ini:** `[keyboard]` `rt`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `left_shift`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for Left Stick Click <a id="key-for-left-stick-click-keyboard-ls"></a>

Up to two keys or mouse buttons that press the controller's left stick click.

* **settings.ini:** `[keyboard]` `ls`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `c`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for Right Stick Click <a id="key-for-right-stick-click-keyboard-rs"></a>

Up to two keys or mouse buttons that press the controller's right stick click.

* **settings.ini:** `[keyboard]` `rs`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `mouse_middle, v`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for Back (Inventory) <a id="key-for-back-inventory-keyboard-back"></a>

Up to two keys or mouse buttons that press the controller's Back: the inventory.

* **settings.ini:** `[keyboard]` `back`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `tab, i`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for Start (Pause) <a id="key-for-start-pause-keyboard-start"></a>

Up to two keys or mouse buttons that press the controller's Start: pause.

* **settings.ini:** `[keyboard]` `start`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `escape, p`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for D-pad Up <a id="key-for-d-pad-up-keyboard-dpad_up"></a>

Up to two keys or mouse buttons that press the controller's D-pad up.

* **settings.ini:** `[keyboard]` `dpad_up`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `up, wheel_up`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for D-pad Down <a id="key-for-d-pad-down-keyboard-dpad_down"></a>

Up to two keys or mouse buttons that press the controller's D-pad down.

* **settings.ini:** `[keyboard]` `dpad_down`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `down, wheel_down`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for D-pad Left <a id="key-for-d-pad-left-keyboard-dpad_left"></a>

Up to two keys or mouse buttons that press the controller's D-pad left.

* **settings.ini:** `[keyboard]` `dpad_left`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `left`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Key for D-pad Right <a id="key-for-d-pad-right-keyboard-dpad_right"></a>

Up to two keys or mouse buttons that press the controller's D-pad right.

* **settings.ini:** `[keyboard]` `dpad_right`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `right`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Move Forward <a id="move-forward-keyboard-move_forward"></a>

Up to two keys or mouse buttons that push the left stick forward.

* **settings.ini:** `[keyboard]` `move_forward`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `w`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Move Back <a id="move-back-keyboard-move_back"></a>

Up to two keys or mouse buttons that pull the left stick back.

* **settings.ini:** `[keyboard]` `move_back`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `s`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Move Left <a id="move-left-keyboard-move_left"></a>

Up to two keys or mouse buttons that push the left stick left.

* **settings.ini:** `[keyboard]` `move_left`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `a`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Move Right <a id="move-right-keyboard-move_right"></a>

Up to two keys or mouse buttons that push the left stick right.

* **settings.ini:** `[keyboard]` `move_right`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `d`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Walk (Hold) <a id="walk-hold-keyboard-walk"></a>

Up to two keys or mouse buttons that, held, move Ken with the left stick only half way: walking instead of running.

* **settings.ini:** `[keyboard]` `walk`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `left_ctrl`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Camera Up <a id="camera-up-keyboard-camera_up"></a>

Up to two keys or mouse buttons that push the right stick up, for turning the camera from the keyboard. None by default: the mouse turns the camera.

* **settings.ini:** `[keyboard]` `camera_up`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `none`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Camera Down <a id="camera-down-keyboard-camera_down"></a>

Up to two keys or mouse buttons that push the right stick down. None by default: the mouse turns the camera.

* **settings.ini:** `[keyboard]` `camera_down`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `none`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Camera Left <a id="camera-left-keyboard-camera_left"></a>

Up to two keys or mouse buttons that push the right stick left. None by default: the mouse turns the camera.

* **settings.ini:** `[keyboard]` `camera_left`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `none`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

#### Camera Right <a id="camera-right-keyboard-camera_right"></a>

Up to two keys or mouse buttons that push the right stick right. None by default: the mouse turns the camera.

* **settings.ini:** `[keyboard]` `camera_right`
* **Values:** up to two keys or mouse buttons, or none ([Key names](#key-names))
* **Default:** `none`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Keyboard and Mouse on
* **Restart:** No

## Gameplay

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Field of View](#field-of-view-display-field_of_view) | `display.field_of_view` | Low | 55 degrees |
| [Camera Distance](#camera-distance-display-camera_distance) | `display.camera_distance` | None | 100% |
| [Camera Shake](#camera-shake-effects-camera_shake) | `effects.camera_shake` | None | 100% |
| [HUD Opacity](#hud-opacity-hud-opacity) | `hud.opacity` | None | 100% |
| [Redrawn Icons](#redrawn-icons-hud-redrawn_icons) | `hud.redrawn_icons` | None | Off |
| [HUD Size](#hud-size-hud-scale) | `hud.scale` | None | 100% |
| [HUD Placement](#hud-placement-hud-placement) | `hud.placement` | None | Not applicable (16:9 only) |
| [Health and Chakra Gauges](#health-and-chakra-gauges-hud-gauges) | `hud.gauges` | None | Shown |
| [Blood Crystals and Targets](#blood-crystals-and-targets-hud-crystals) | `hud.crystals` | None | Shown |
| [Weapon and Ninja Tool](#weapon-and-ninja-tool-hud-weapons) | `hud.weapons` | None | Shown |
| [Combo and Finishing Blows](#combo-and-finishing-blows-hud-combo) | `hud.combo` | None | Shown |
| [Messages and Item Log](#messages-and-item-log-hud-messages) | `hud.messages` | None | Shown |
| [Key Guide and Tutorials](#key-guide-and-tutorials-hud-key_guide) | `hud.key_guide` | None | Shown |
| [Subtitle Size](#subtitle-size-hud-subtitle_size) | `hud.subtitle_size` | None | 100% |
| [Subtitle Colour](#subtitle-colour-hud-subtitle_colour) | `hud.subtitle_colour` | None | Cream |
| [Dark Box Behind Subtitles](#dark-box-behind-subtitles-hud-subtitle_box) | `hud.subtitle_box` | None | Off |
| [QTE Time](#qte-time-controls-qte_time) | `controls.qte_time` | None | Original |
| [Hold Instead of Mashing](#hold-instead-of-mashing-controls-mashing_aid) | `controls.mashing_aid` | None | Off (not in the Xbox 360 version) |
| [Damage Taken](#damage-taken-modifiers-damage_taken) | `modifiers.damage_taken` | None | Original |
| [Enemy Health](#enemy-health-modifiers-enemy_health) | `modifiers.enemy_health` | None | Original |
| [Chakra](#chakra-modifiers-endless_chakra) | `modifiers.endless_chakra` | None | Original |
| [Healing](#healing-modifiers-healing) | `modifiers.healing` | None | Original |
| [Enemy Drops](#enemy-drops-modifiers-enemy_drops) | `modifiers.enemy_drops` | None | Original |
| [Cut Content](#cut-content-cut_content-enabled) | `cut_content.enabled` | None | Not applicable |
| [Language](#language-game-language) | `game.language` | None | The console's language |

### Camera

#### Field of View <a id="field-of-view-display-field_of_view"></a>

How much the camera takes in, up and down, in gameplay: 55 degrees is the game's (about 86 across on a 16:9 screen). The fight camera that frames the enemies widens by as much; the cutscenes keep theirs. A wider view shows more around Ken, and objects look smaller.

* **settings.ini:** `[display]` `field_of_view`
* **Values:** 40 degrees to 90 degrees (the menus step by 5)
* **Default:** `55`
* **Xbox 360:** 55 degrees
* **Cost:** Low. Not measured. A wider view puts more of the scene on screen.
* **Restart:** No

#### Camera Distance <a id="camera-distance-display-camera_distance"></a>

How far the camera stays from Ken in gameplay and in fights, as a share of the game's. It still comes in closer where a wall is in the way.

* **settings.ini:** `[display]` `camera_distance`
* **Values:** 60% to 160% (the menus step by 10)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Camera Shake <a id="camera-shake-effects-camera_shake"></a>

How hard the camera shakes when big blows land, the ground is struck or something blows up. Lower it, or turn it off, if the shaking is too much.

* **settings.ini:** `[effects]` `camera_shake`
* **Values:** `0`: Off; or 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

### HUD

#### HUD Opacity <a id="hud-opacity-hud-opacity"></a>

How see-through the gauges, counters, weapons, messages and key guide are; at 0 they are hidden. It does not change the button prompts, the subtitles, the objective, the boss gauges or the markers over enemies.

* **settings.ini:** `[hud]` `opacity`
* **Values:** 0% to 100% (the menus step by 1)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Redrawn Icons <a id="redrawn-icons-hud-redrawn_icons"></a>

The HUD's weapons, sprays, ammunition, elements, numerals and button prompts drawn anew, large and sharp, in the same shapes and colours. Off shows the game's own small pictures, or a texture pack's.

* **settings.ini:** `[hud]` `redrawn_icons`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

#### HUD Size <a id="hud-size-hud-scale"></a>

The size of the gauges, counters, weapons, messages, key guide, boss gauges, timer and radio messages, each kept at its corner or edge of the screen. The button prompts, the subtitles and the objective keep their size.

* **settings.ini:** `[hud]` `scale`
* **Values:** 50% to 150% (the menus step by 10)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### HUD Placement <a id="hud-placement-hud-placement"></a>

With a wider (or taller) picture than 16:9: At the picture's edges puts the gauges, counters and the rest at the corners of the whole picture, with the near-death vignette and the cutscene bars across it. In the 16:9 middle keeps the HUD where it would be on a 16:9 screen, as the menus are, which is easier to take in on a very wide monitor.

* **settings.ini:** `[hud]` `placement`
* **Values:** `edges`: At the picture's edges; `box`: In the 16:9 middle
* **Default:** `edges`
* **Xbox 360:** Not applicable (16:9 only)
* **Cost:** None
* **Needs:** An aspect ratio other than 16:9
* **Restart:** No

#### Health and Chakra Gauges <a id="health-and-chakra-gauges-hud-gauges"></a>

Ken's health and Chakra gauges. Hide them for a cleaner screen, for example for screenshots or videos.

* **settings.ini:** `[hud]` `gauges`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

#### Blood Crystals and Targets <a id="blood-crystals-and-targets-hud-crystals"></a>

The Blood Crystal count, the enemies or targets left, and the crystals each kill adds.

* **settings.ini:** `[hud]` `crystals`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

#### Weapon and Ninja Tool <a id="weapon-and-ninja-tool-hud-weapons"></a>

The weapon in Ken's hands and the ninja tool chosen.

* **settings.ini:** `[hud]` `weapons`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

#### Combo and Finishing Blows <a id="combo-and-finishing-blows-hud-combo"></a>

The hit combo, the TODOME counters and letters, and the proverbs after a fight.

* **settings.ini:** `[hud]` `combo`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

#### Messages and Item Log <a id="messages-and-item-log-hud-messages"></a>

The system messages and the list of items picked up.

* **settings.ini:** `[hud]` `messages`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

#### Key Guide and Tutorials <a id="key-guide-and-tutorials-hud-key_guide"></a>

The button hints at the bottom of the screen and the tutorials' text. Once you know the controls you can hide them.

* **settings.ini:** `[hud]` `key_guide`
* **Values:** `shown`: Shown; `hidden`: Hidden
* **Default:** `shown`
* **Xbox 360:** Shown
* **Cost:** None
* **Restart:** No

### Subtitles

#### Subtitle Size <a id="subtitle-size-hud-subtitle_size"></a>

The size of the subtitles. They grow from the bottom of the picture up, and a line too long for the screen goes on to the next.

* **settings.ini:** `[hud]` `subtitle_size`
* **Values:** 100% to 150% (the menus step by 5)
* **Default:** `100`
* **Xbox 360:** 100%
* **Cost:** None
* **Restart:** No

#### Subtitle Colour <a id="subtitle-colour-hud-subtitle_colour"></a>

The colour of the subtitles' letters. Yellow and Jade stand out most over a bright picture.

* **settings.ini:** `[hud]` `subtitle_colour`
* **Values:** `cream`: Cream; `white`: White; `jade`: Jade; `yellow`: Yellow
* **Default:** `cream`
* **Xbox 360:** Cream
* **Cost:** None
* **Restart:** No

#### Dark Box Behind Subtitles <a id="dark-box-behind-subtitles-hud-subtitle_box"></a>

A see-through dark box behind the subtitles, the easiest to read over a bright picture.

* **settings.ini:** `[hud]` `subtitle_box`
* **Values:** `true`: On; `false`: Off
* **Default:** `false`
* **Xbox 360:** Off
* **Cost:** None
* **Restart:** No

### Assistance

#### QTE Time <a id="qte-time-controls-qte_time"></a>

How long a button prompt waits for its press. The scene slows down with it while it is up (the game's own slow motion for its prompts, made stronger), so the prompt, the action and the best moment to press stay together. The sound keeps its pace.

* **settings.ini:** `[controls]` `qte_time`
* **Values:** `100`: Original; `150`: 1.5 times; `200`: Twice; `300`: Three times
* **Default:** `100`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Hold Instead of Mashing <a id="hold-instead-of-mashing-controls-mashing_aid"></a>

Holding A, B, X or Y for a quarter of a second repeats it 15 times a second, while a prompt asks you to tap a button fast. Everywhere else a held button stays held, so charged moves such as the Cyclone Shuriken still work.

* **settings.ini:** `[controls]` `mashing_aid`
* **Values:** `false`: Off; `true`: On
* **Default:** `false`
* **Xbox 360:** Off (not in the Xbox 360 version)
* **Cost:** None
* **Restart:** No

### Modifiers

#### Damage Taken <a id="damage-taken-modifiers-damage_taken"></a>

What each hit takes from Ken. One hit: any of them is the end. Falls, missed button prompts and the vehicles he rides are as always. While any modifier is on, achievements, boss times and mission results do not count.

* **settings.ini:** `[modifiers]` `damage_taken`
* **Values:** `0`: None; `50`: Half; `100`: Original; `200`: Double; `300`: Triple; `one_hit`: One hit
* **Default:** `100`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Enemy Health <a id="enemy-health-modifiers-enemy_health"></a>

The health of every enemy, bosses too, on top of the difficulty you chose. A change counts from the next mission you start. While any modifier is on, achievements, boss times and mission results do not count.

* **settings.ini:** `[modifiers]` `enemy_health`
* **Values:** `50`: 50%; `75`: 75%; `100`: Original; `150`: 150%; `200`: 200%; `300`: 300%
* **Default:** `100`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Chakra <a id="chakra-modifiers-endless_chakra"></a>

Never runs out: Ninpo and Ninja Vision take no Chakra. While any modifier is on, achievements, boss times and mission results do not count.

* **settings.ini:** `[modifiers]` `endless_chakra`
* **Values:** `false`: Original; `true`: Never runs out
* **Default:** `false`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Healing <a id="healing-modifiers-healing"></a>

How much of his health Ken gets back in a fight. He still starts again with all of it after a Game Over. While any modifier is on, achievements, boss times and mission results do not count.

* **settings.ini:** `[modifiers]` `healing`
* **Values:** `0`: None; `50`: Half; `100`: Original
* **Default:** `100`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

#### Enemy Drops <a id="enemy-drops-modifiers-enemy_drops"></a>

How much enemies leave behind. While any modifier is on, achievements, boss times and mission results do not count.

* **settings.ini:** `[modifiers]` `enemy_drops`
* **Values:** `100`: Original; `200`: Double; `300`: Triple
* **Default:** `100`
* **Xbox 360:** Original
* **Cost:** None
* **Restart:** No

### Extras

#### Cut Content <a id="cut-content-cut_content-enabled"></a>

A button in the F1 menu, on the title screen, that opens pictures and textures which were made for the game and left out of it. They are read from your own disc. Entries that give away the story's ending stay closed until you have finished it, unless you choose to see them. Off removes the button.

* **settings.ini:** `[cut_content]` `enabled`
* **Values:** `false`: Off; `true`: On
* **Default:** `true`
* **Xbox 360:** Not applicable
* **Cost:** None. Nothing of it runs until you open it.
* **Restart:** No

### Language

#### Language <a id="language-game-language"></a>

The console's language setting, as the Xbox 360 would give it to the game: the game's text until a save is loaded, and the language a new save starts with. Automatic uses Windows' display language when the game has it (English, Japanese, German, French, Spanish, Italian, Korean, Traditional Chinese, Polish, Russian or Brazilian Portuguese), else English. A save keeps its own, set in the game's Options (Text Language, Voice Language, Subtitles). Portuguese (Brazil), translated by Lucaz "BIG BOSS" Andrade, takes the place of English: a save set to another language needs English as its Text Language. The voices, the ending song and this version's own settings stay as they are. The game reads it as it starts, so restart the game to switch.

* **settings.ini:** `[game]` `language`
* **Values:** `auto`: Automatic; `english`: English; `japanese`: Japanese; `german`: German; `french`: French; `spanish`: Spanish; `italian`: Italian; `korean`: Korean; `chinese`: Chinese (Traditional); `polish`: Polish; `russian`: Russian; `portuguese`: Portuguese (Brazil)
* **Default:** `auto`
* **Xbox 360:** The console's language
* **Cost:** None
* **Restart:** Yes, the next start

## Advanced

| Setting | settings.ini | Cost | Xbox 360 |
|---|---|---|---|
| [Texture Pack Memory](#texture-pack-memory-graphics-texture_pack_memory) | `graphics.texture_pack_memory` | None | Not applicable |
| [Game Files](#game-files-game-folder) | `game.folder` | None | Not applicable |
| [Save Backups Kept](#save-backups-kept-launcher-save_backups) | `launcher.save_backups` | None | Not applicable |
| [Check for Updates Automatically](#check-for-updates-automatically-launcher-check_updates) | `launcher.check_updates` | None | Not applicable |
| [What's New Seen](#whats-new-seen-launcher-last_seen_version) | `launcher.last_seen_version` | None | Not applicable |
| [Close the Launcher on Play](#close-the-launcher-on-play-launcher-close_on_play) | `launcher.close_on_play` | None | Not applicable |
| [Launcher Window Left](#launcher-window-left-launcher-window_x) | `launcher.window_x` | None | Not applicable |
| [Launcher Window Top](#launcher-window-top-launcher-window_y) | `launcher.window_y` | None | Not applicable |
| [Launcher Window Width](#launcher-window-width-launcher-window_width) | `launcher.window_width` | None | Not applicable |
| [Launcher Window Height](#launcher-window-height-launcher-window_height) | `launcher.window_height` | None | Not applicable |
| [Launcher Window Maximised](#launcher-window-maximised-launcher-window_maximized) | `launcher.window_maximized` | None | Not applicable |
| [Welcome Card](#welcome-card-launcher-first_run) | `launcher.first_run` | None | Not applicable |
| [Include My PC Specs](#include-my-pc-specs-report-include_specs) | `report.include_specs` | None | Not applicable |

### Texture packs

#### Texture Pack Memory <a id="texture-pack-memory-graphics-texture_pack_memory"></a>

How much video memory the replacement textures may use. Automatic takes what Windows gives the game, less what the rest of the game uses. Past the limit, replacements not drawn for ten seconds make room, and the game's own textures show for the rest.

* **settings.ini:** `[graphics]` `texture_pack_memory`
* **Values:** `auto`: Automatic; or 256 MB to 65536 MB
* **Default:** `auto`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Needs:** Texture Packs on
* **Restart:** No

### Game files

#### Game Files <a id="game-files-game-folder"></a>

Where the game's files are: the folder installed from your disc (with default.xex in it) or the disc image (.iso) itself. Chosen when you set up the game; change it here if you move them. The game uses the new place the next time it starts.

* **settings.ini:** `[game]` `folder`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Yes, the next start

### Save backups

#### Save Backups Kept <a id="save-backups-kept-launcher-save_backups"></a>

Before the game starts, the launcher copies your saves (your progress, the game's own options and your achievements) into the backups folder next to the game, when they changed since the last copy. This is how many copies it keeps: the oldest go first. Off makes none; the copies already made stay until you delete them.

* **settings.ini:** `[launcher]` `save_backups`
* **Values:** `0`: Off; or 0 to 30 (the menus step by 1)
* **Default:** `10`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

### Launcher

#### Check for Updates Automatically <a id="check-for-updates-automatically-launcher-check_updates"></a>

When the launcher opens, it asks the public release page for the latest version's number and tells you when a newer one is out. It is one anonymous request: nothing about you, your PC or your game is sent. Off, the launcher never goes online by itself; Check for updates (About, What's new) asks once, when you press it. Set on the What's new page.

* **settings.ini:** `[launcher]` `check_updates`
* **Default:** `false`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### What's New Seen <a id="whats-new-seen-launcher-last_seen_version"></a>

The version whose What's new the launcher last offered on the Play page. The launcher keeps it by itself.

* **settings.ini:** `[launcher]` `last_seen_version`
* **Default:** `none`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Close the Launcher on Play <a id="close-the-launcher-on-play-launcher-close_on_play"></a>

Closes the launcher once the game starts. Off keeps it open behind the game.

* **settings.ini:** `[launcher]` `close_on_play`
* **Values:** `true`: On; `false`: Off
* **Default:** `true`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Launcher Window Left <a id="launcher-window-left-launcher-window_x"></a>

Where the launcher's window was left, in pixels from the left of the desktop. The launcher keeps it by itself.

* **settings.ini:** `[launcher]` `window_x`
* **Default:** `0`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Launcher Window Top <a id="launcher-window-top-launcher-window_y"></a>

Where the launcher's window was left, in pixels from the top of the desktop. The launcher keeps it by itself.

* **settings.ini:** `[launcher]` `window_y`
* **Default:** `0`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Launcher Window Width <a id="launcher-window-width-launcher-window_width"></a>

The launcher window's width in pixels; 0 opens it at its standard size in the middle of the main monitor.

* **settings.ini:** `[launcher]` `window_width`
* **Default:** `0`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Launcher Window Height <a id="launcher-window-height-launcher-window_height"></a>

The launcher window's height in pixels.

* **settings.ini:** `[launcher]` `window_height`
* **Default:** `0`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Launcher Window Maximised <a id="launcher-window-maximised-launcher-window_maximized"></a>

Whether the launcher's window was left maximised.

* **settings.ini:** `[launcher]` `window_maximized`
* **Default:** `false`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

#### Welcome Card <a id="welcome-card-launcher-first_run"></a>

Whether the launcher still has to show its welcome card, which offers the settings recommended for this PC. It is turned off once you choose Apply or Keep on the card.

* **settings.ini:** `[launcher]` `first_run`
* **Default:** `true`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** Only the launcher uses it

### Bug reports

#### Include My PC Specs <a id="include-my-pc-specs-report-include_specs"></a>

Whether a bug report (the launcher's Report a bug, or the game's F1 menu) includes this PC's specs: the processor, the graphics card and its driver's version, the memory, Windows' version and build, and the main display's resolution and refresh rate. Never names, user names, serial numbers or network details. Off until you tick it on the report's form, which then remembers it. The report says whether they were included.

* **settings.ini:** `[report]` `include_specs`
* **Default:** `false`
* **Xbox 360:** Not applicable
* **Cost:** None
* **Restart:** No

## Controller buttons

`button_<the game's button>` takes one of these (the controller's), or `none`:

| settings.ini | Button |
|---|---|
| `a` | A |
| `b` | B |
| `x` | X |
| `y` | Y |
| `lb` | LB |
| `rb` | RB |
| `lt` | LT |
| `rt` | RT |
| `ls` | Left stick click |
| `rs` | Right stick click |
| `back` | Back |
| `start` | Start |
| `dpad_up` | D-pad up |
| `dpad_down` | D-pad down |
| `dpad_left` | D-pad left |
| `dpad_right` | D-pad right |

## Key names

Each `[keyboard]` input takes up to two keys, separated by a comma, or `none`: `a` to `z`, `0` to `9`,
`f1` to `f24`, `numpad_0` to `numpad_9`, and these: `mouse_left`, `mouse_right`, `mouse_middle`, `mouse_4`, `mouse_5`, `wheel_up`, `wheel_down`, `backspace`, `tab`, `enter`, `pause`, `caps_lock`, `escape`, `space`, `page_up`, `page_down`, `end`, `home`, `left`, `up`, `right`, `down`, `insert`, `delete`, `numpad_multiply`, `numpad_add`, `numpad_subtract`, `numpad_decimal`, `numpad_divide`, `left_shift`, `right_shift`, `left_ctrl`, `right_ctrl`, `left_alt`, `right_alt`, `semicolon`, `equals`, `comma`, `minus`, `period`, `slash`, `backtick`, `left_bracket`, `backslash`, `right_bracket`, `quote`.
F1, F2, F11 and F12 belong to the menu, the comparison with the original, the frame log and screenshots;
F3 is photo mode unless it is bound to something.
