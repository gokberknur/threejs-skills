# Post-processing and atmosphere (three.js r188)

## When to read this
Building the effect stack (bloom, AO, SSR/SSGI, DoF, motion blur, god rays, grain/vignette/CA, LUT, outline) on WebGLRenderer (EffectComposer / `renderer.setEffects`) or WebGPURenderer (`RenderPipeline` + TSL nodes), and the atmosphere layer (fog, sky, water, reflections, refraction, particles, volumes, clouds). Read `color-and-tone-mapping.md` first: pass ordering relative to tone mapping is the top source of bugs.

## Contents
1. Pipelines side by side (WebGL, WebGL built-in, WebGPU)
2. Pass ordering rules
3. Effects with default parameters (WebGL | WebGPU)
4. Atmosphere: fog, sky, water, reflections, refraction, particles, volumes, clouds
5. Cinematic look checklist (impact per effort)
6. Stack A: realistic product
7. Stack B: stylized / game
8. Stack C: cinematic exterior
9. Performance notes
10. See also

## 1. Pipelines
### WebGL: EffectComposer
```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

renderer.toneMapping = THREE.ACESFilmicToneMapping;       // consumed by OutputPass
const composer = new EffectComposer(renderer);            // default targets: HalfFloatType
composer.setPixelRatio(Math.min(devicePixelRatio, 2));    // call BEFORE setSize
composer.setSize(innerWidth, innerHeight);
composer.addPass(new RenderPass(scene, camera));          // beauty
/* ...linear HDR effects... */
composer.addPass(new OutputPass());                       // tone map + sRGB
/* ...display-referred effects (FXAA, LUT, grain)... */
renderer.setAnimationLoop(() => composer.render());       // composer.render(deltaTime?)
```
- The last enabled pass renders to the screen automatically (`renderToScreen`); set `composer.renderToScreen = false` for composers that feed another (selective bloom). `insertPass(pass, index)`, `removePass`, `isLastEnabledPass`, `reset`, `dispose`, `swapBuffers` exist.
- Resize: `renderer.setSize(w,h); composer.setSize(w,h)` (passes with their own buffers get `setSize`).
- Custom effect: `new ShaderPass(MyShader)` (`CopyShader`, `VignetteShader`, `RGBShiftShader`, `BleachBypassShader`, `SepiaShader`, `BrightnessContrastShader` ship in `three/addons/shaders/`).
- MSAA: pass a `WebGLRenderTarget` with `samples: 4, type: HalfFloatType` to the composer constructor, or use SSAA/FXAA/SMAA.
- Masking: `MaskPass`/`ClearMaskPass` (example `webgl_postprocessing_masking`); `renderPass.clearAlpha = 0` for transparent canvases.

### WebGL built-in chain (new in r186): `setEffects`
```js
const renderer = new THREE.WebGLRenderer({ antialias: true, outputBufferType: THREE.HalfFloatType }); // HalfFloat/Float required
renderer.toneMapping = THREE.AgXToneMapping;
renderer.setEffects([bloomPass /*, more passes */]);     // no OutputPass (warns). setEffects(null) to disable
renderer.render(scene, camera);
```
MSAA scene target (4 samples with `antialias`), effects ping-pong on half-float targets, then built-in tone mapping + sRGB. If the first effect is a `RenderPass` it renders the scene itself. Passes need `render(renderer, writeBuffer, readBuffer, dt)`, optional `setSize`, `enabled`, `needsSwap`. Examples: `webgl_shaders_ocean`, `webgl_watch`, `webgl_postprocessing_effects`. Effects needing sRGB input (FXAA, LUT) cannot go after the built-in output, so use EffectComposer for those.

### WebGPU: RenderPipeline
(`PostProcessing` was renamed `RenderPipeline` in r183; the old class is a deprecated wrapper. Use `RenderPipeline`.) `WebGPURenderer` only.
```js
import * as THREE from 'three/webgpu';
import { pass, mrt, output, emissive, velocity, normalView, renderOutput } from 'three/tsl';

const renderer = new THREE.WebGPURenderer({ antialias: true });  // outputBufferType defaults to HalfFloat
await renderer.init();
renderer.toneMapping = THREE.ACESFilmicToneMapping;              // applied automatically at the end
const rp = new THREE.RenderPipeline(renderer);
const scenePass = pass(scene, camera);                           // options e.g. { samples: 4 } via scenePass.options
const color = scenePass.getTextureNode('output');
const depth = scenePass.getTextureNode('depth');
rp.outputNode = color;                                           // compose nodes here
// rp.outputColorTransform = false  -> you call renderOutput(node) yourself (FXAA / LUT / grain after)
// rp.needsUpdate = true            -> after replacing outputNode
renderer.setAnimationLoop(() => rp.render());                    // not renderer.render()
```
`antialias: true` makes every `pass()` 4x MSAA (`options.samples` defaults to `renderer.samples`). On the WebGPU backend, SSR and TRAA fail validation when their depth comes from a multisampled pass: give that pass `{ samples: 0 }`, or create the renderer without `antialias`. The WebGL 2 backend runs them with a multisampled pass too.
`mrt({ output, emissive, velocity, normal: packNormalToRGB(normalView), ... })` via `scenePass.setMRT(...)` produces extra attachments in ONE render; read them with `getTextureNode(name)`; depth is free (`'depth'`), `getLinearDepthNode()`, `getViewZNode()`. Reduce bandwidth: `scenePass.getTexture('normal').type = THREE.UnsignedByteType` (pack normals with `packNormalToRGB`/`unpackRGBToNormal`, wrap with `sample(uv => ...)`); the `output` attachment takes its type from `pass(scene, camera, { type })` (r188), and attachments created afterwards copy it. `pass(scene, camera).setResolutionScale(.25)`, `.setLayers(layers)`, `.contextNode` (`builtinAOContext`, `builtinIndirectDiffuseContext`, `builtinIndirectSpecularContext`; `builtinGIContext` was removed in r188).

### Equivalent map
| Concept | WebGL EffectComposer | WebGPU RenderPipeline |
|---|---|---|
| Manager | `EffectComposer` | `RenderPipeline` |
| Beauty | `RenderPass` | `pass(scene, camera)` |
| Tone map + sRGB | `OutputPass` | automatic, or `renderOutput()` with `outputColorTransform=false` |
| Extra buffers | separate depth/normal passes inside pass | `mrt({...})` |
| Chain | `addPass` order | node composition |
| Loop | `composer.render()` | `rp.render()` |
| Resize | `composer.setSize` | handled by renderer |

## 2. Pass ordering (why)
Linear HDR (before tone map): AO (modulates ambient), SSR, SSGI, godrays, DoF, motion blur, bloom (needs > 1 values), lens flare, TAA/TRAA, fog (if post). Then tone mapping/sRGB. Then display-referred: FXAA/SMAA (SMAA is used pre-output in `webgpu_postprocessing_ssr_mirror` and post-RenderPass in `webgl_postprocessing_smaa`; both work, FXAA must be post), LUT grading, film grain, vignette, chromatic aberration, sharpen, dithering. Reason: bloom thresholds and DoF bokeh weights depend on real scene energy; LUTs and grain are authored in display space.
Canonical WebGL order: `RenderPass -> BokehPass -> UnrealBloomPass -> OutputPass -> (LUTPass/FilmPass/ShaderPass(Vignette)) -> FXAAPass`. r188 removed the WebGL AO passes and `SSRPass`: AO and SSR need `WebGPURenderer`, where they run between a pre-pass and the beauty pass and enter it through `contextNode` (3.2, 3.3).

## 3. Effects
All values are starting points; tune by eye with exposure fixed.

### 3.1 Bloom
Why: real lenses scatter strong highlights. Bloom of everything (low threshold) = foggy/"dreamy"; use for emissives and suns only.
WebGL (`UnrealBloomPass(resolution, strength, radius, threshold)`; props `strength`, `radius`, `threshold`):
```js
const bloom = new UnrealBloomPass(new THREE.Vector2(innerWidth, innerHeight), 0.5, 0.4, 0.95);
composer.addPass(bloom);   // after RenderPass (and after AO/DoF), before OutputPass
// defaults in official demo: strength 1, radius 0.5, threshold 0 (everything blooms; reduce)
```
Recommended: threshold 0.85-1.0 (linear luminance; > 1 = only HDR emissives), strength 0.2-0.8 (subtle) up to 1.5 (neon), radius 0.3-0.6. Lower `toneMappingExposure` ~ bloom looks stronger: tune together.
Selective bloom (WebGL), two options:
1. Emissive-driven (approximate): make glowing materials `emissive` with `emissiveIntensity` 3-10 and `threshold ~1`. Cheapest, but not truly selective: in an HDR scene bright speculars, the sun disc or a hot sky also exceed 1 and bloom. Fine for "neon looks glowy"; when the user asks for bloom ONLY on specific objects, use option 2.
2. Layers (`webgl_postprocessing_unreal_bloom_selective`): `bloomLayer = new THREE.Layers(); bloomLayer.set(1)`; render a `bloomComposer` (`renderToScreen=false`, HalfFloat target) with non-bloom meshes swapped to a black material (`scene.traverse(darkenNonBloomed)`), then `finalComposer` mixes `bloomComposer.renderTarget2.texture` via a `ShaderPass` (additive) before `OutputPass`. Two scene renders.
WebGPU (`bloom(node, strength = 1, radius = 0, threshold = 0)`; uniforms `.strength/.radius/.threshold` are nodes: set `.value`):
```js
import { bloom } from 'three/addons/tsl/display/BloomNode.js';
const b = bloom(color, 0.5, 0.4, 0.95);
rp.outputNode = color.add(b);        // bloom returns only the glow; add it to the beauty
b.setResolutionScale(0.5);           // cheaper
```
Selective via MRT emissive (example `webgpu_postprocessing_bloom_emissive`):
```js
scenePass.setMRT(mrt({ output, emissive }));
const em = scenePass.getTextureNode('emissive');
rp.outputNode = scenePass.getTextureNode().add(bloom(em, 2.5, 0.5));  // only emissive buffer blooms
```
Per-object intensity (example `webgpu_postprocessing_bloom_selective`): `material.mrtNode = mrt({ bloomIntensity: uniform(1) })`, scene pass default `bloomIntensity: float(0)`, `bloom(output.mul(bloomIntensityTex))`, `rp.outputColorTransform = false; rp.outputNode = out.add(b).renderOutput()`.

### 3.2 Ambient occlusion
Why: contact darkening where indirect light is blocked; grounds objects and gives crevice depth. GTAO > SSAO (SSAO is cheaper and self-denoised).
WebGL: none since r188. `GTAOPass`, `SAOPass`, `SSAOPass` and their shaders were removed, and `EffectComposer` has no AO pass. Bake AO into `aoMap`/lightmaps, add a contact shadow and shadow catcher (shadows file), or move to `WebGPURenderer` for the nodes below (it falls back to a WebGL 2 backend without WebGPU; `forceWebGL: true` forces that backend).
WebGPU (`ao(depth, normal, camera)` from `GTAONode`, or `ssao(...)` from `SSAONode`). Radius in world units: ~ 0.1-0.5 of object scale (0.25 default); big radius = halos. AO applied to ambient only through `builtinAOContext` (physically right, no halos on lit surfaces):
```js
import { ao } from 'three/addons/tsl/display/GTAONode.js';
import { pass, mrt, normalView, velocity, sample, packNormalToRGB, unpackRGBToNormal, screenUV, builtinAOContext } from 'three/tsl';
const pre = pass(scene, camera, { type: THREE.UnsignedByteType });   // 8-bit normals (`type` option new in r188)
pre.setMRT(mrt({ output: packNormalToRGB(normalView), velocity }));
pre.getTexture('velocity').type = THREE.HalfFloatType;                 // attachments copy the 8-bit type, velocity needs half floats
const preNormal = sample(uv => unpackRGBToNormal(pre.getTextureNode().sample(uv)));
const preDepth = pre.getTextureNode('depth');
const g = ao(preDepth, preNormal, camera);          // uniforms: radius 0.25, samples 16, thickness 1, scale 1; resolutionScale 1 (use 0.5)
g.resolutionScale = 0.5;  g.useTemporalFiltering = true;   // with TRAA
g.scale.value = 1.5;                                // r188 multi-bounce AO weakens occlusion on bright and metallic surfaces: raise scale (the example moved 0.8 -> 1.5)
const main = pass(scene, camera);
main.contextNode = builtinAOContext(g.getTextureNode().sample(screenUV).r);
```
(`distanceExponent`, `distanceFallOff` deprecated r186.) `ssao(depth, normal, camera)`: `radius` 0.5, `intensity` 1 (the example uses 3 since r188), `bias` 0.025, `samples` 16, `blurEnabled` true, `blurSharpness` 2; it needs no TRAA, so use MSAA (`main.options.samples = 4`). Optional denoiser when not using TRAA: `denoise(aoTex, { depth, normal, camera })` from `DenoiseNode.js` (r188 signature; it was `denoise(node, depth, normal, camera)`), `temporalDenoise(node, options)` to accumulate over time. Example `webgpu_postprocessing_ao` (switches GTAO | SSAO).

### 3.3 SSR / SSGI
SSR: sharp reflections of on-screen things on glossy/metal floors. Misses fall back to the env map. Cost medium-high; fails at screen edges.
WebGL: none since r188. `SSRPass`, `SSRShader` and `ReflectorForSSRPass` were removed. For planar floors use `Reflector` (section 4), otherwise env maps, or move to `WebGPURenderer`.
WebGPU (`ssr(color, depth, normal, { camera, stochastic, metalnessNode, roughnessNode, reflectNonMetals, binaryRefine })`). r188 changed the integration: the node no longer returns a color to add to the beauty. It runs between a pre-pass and the beauty pass, traces the previous frame through `reprojectedBeauty()`, and outputs radiance with coverage in alpha that the materials shade with their own BRDF through `builtinIndirectSpecularContext()`; the rest of the coverage is filled by the environment.
```js
import { pass, mrt, normalView, metalness, roughness, velocity, velocityViewZ, vec2, vec3, sample, screenUV, packNormalToOctahedral, unpackOctahedralToNormal, builtinIndirectSpecularContext } from 'three/tsl';
import { ssr } from 'three/addons/tsl/display/SSRNode.js';
import { reprojectedBeauty } from 'three/addons/tsl/display/ReprojectedBeautyNode.js';
import { smaa } from 'three/addons/tsl/display/SMAANode.js';
// order: pre-pass -> SSR -> beauty -> SMAA
const pre = pass(scene, camera, { samples: 0 }); pre.transparent = false; // samples 0: SSR fails on a multisampled pre-pass (WebGPU backend)
pre.setMRT(mrt({ output: packNormalToOctahedral(normalView), metalrough: vec2(metalness, roughness), velocity: vec3(velocity, velocityViewZ) }));
const preNormal = pre.getTextureNode(), preDepth = pre.getTextureNode('depth'), mr = pre.getTextureNode('metalrough');
const nTex = pre.getTexture('output'); nTex.format = THREE.RGFormat; nTex.minFilter = nTex.magFilter = THREE.NearestFilter; // octahedral normals cannot be filtered
const mrTex = pre.getTexture('metalrough'); mrTex.type = THREE.UnsignedByteType; mrTex.format = THREE.RGFormat;
pre.getTexture('velocity').format = THREE.RGBAFormat;
const sceneNormal = sample(uv => unpackOctahedralToNormal(preNormal.sample(uv).rg));
const beauty = pass(scene, camera);                  // defined before SSR: SSR traces its previous frame
const s = ssr(reprojectedBeauty(beauty, pre), preDepth, sceneNormal, { camera, metalnessNode: mr.r });
s.quality.value = 0.5; s.maxDistance.value = 1; s.intensity.value = 1; s.thickness.value = 0.03; // defaults: quality .5, maxDistance 1, thickness .1
s.blurQuality = 1;                                   // 1..3, default 2; reflectNonMetals, binaryRefine, resolutionScale also exist
beauty.contextNode = builtinIndirectSpecularContext(s.getBlurredTextureNode(roughness).sample(screenUV)); // blurred by each material's roughness
rp.outputNode = smaa(beauty.getTextureNode('output'));
```
Pattern from `webgpu_postprocessing_ssr_mirror` (one mirror ray per pixel, then a roughness-driven blur). `{ stochastic: true, roughnessNode: mr.g }` traces GGX rays instead: better on rough surfaces but noisy, so the example denoises it with `temporalReproject()` + `recurrentDenoise()` and resolves with TRAA (`webgpu_postprocessing_ssr_stochastic`; animated scene: `webgpu_postprocessing_ssr_animation`). Removed from the node in r188: `envImportanceSampling`, `setEnvMap()`, `environmentIntensity`, `setHistory()`.
SSGI (WebGPU only): `ssgi(beauty, depth, normal, camera)` from `SSGINode`; props `sliceCount` (default 1), `stepCount` (12; 8 used), `radius` 12, `giIntensity` 10 (8 used), `aoIntensity` 1, `thickness` 1, `useTemporalFiltering`; outputs `getAONode()`, `getGINode()`. r188 integration (same shape as SSR): pre-pass MRT `output: packNormalToRGB(normalView), velocity: vec3(velocity, velocityViewZ)`, then `ssgi(rtt(reprojectedBeauty(beautyPass, prePass)), depth, normal, camera)`, then `beautyPass.contextNode = builtinIndirectDiffuseContext(vec4(gi.sample(screenUV).rgb.mul(Math.PI), ao.sample(screenUV).r.oneMinus()))` (irradiance in rgb, coverage in alpha), then `traa(beautyColor, depth, velocity, camera)`. The r187 composite `beauty.rgb * ao + diffuse.rgb * gi` and its `diffuseColor` MRT are gone, like `builtinGIContext()`. Examples `webgpu_postprocessing_ssgi`, `webgpu_postprocessing_ssgi_ballpool`. For large static interiors prefer `LightProbeGrid`/VXGI.

### 3.4 Depth of field
Why: shallow DoF = scale and focus; most effective for macro/product and cinematic stills. Physical aperture is faked.
WebGL `BokehPass(scene, camera, { focus, aperture, maxblur })` (renders its own depth):
```js
composer.addPass(new BokehPass(scene, camera, { focus: 3.0, aperture: 0.0002, maxblur: 0.01 })); // focus = world distance along view
// pass.uniforms.focus.value / aperture.value / maxblur.value at runtime; the demo uses aperture = 5 * 0.00001 with focus 500 (scene-scale dependent)
```
Class defaults (focus 1, aperture 0.025) assume a unit scale; reduce aperture for large scenes. Update `focus` from a raycast to the cursor / subject distance; animate with damping (rack focus).
WebGPU:
```js
import { dof } from 'three/addons/tsl/display/DepthOfFieldNode.js';
const focusDistance = uniform(5), focalLength = uniform(0.5), bokehScale = uniform(3);
rp.outputNode = dof(color, scenePass.getViewZNode(), focusDistance, focalLength, bokehScale);
```
Example uses focusDistance 500, focalLength 200, bokehScale 10 on a ~1000-unit scene: scale `focusDistance` to world units; larger `bokehScale` = bigger discs; `focalLength` widens the in-focus band. `webgpu_postprocessing_dof`, `_dof_basic`.

### 3.5 Motion blur
WebGPU only (velocity buffer): 
```js
import { motionBlur } from 'three/addons/tsl/display/MotionBlur.js';
scenePass.setMRT(mrt({ output, velocity }));
rp.outputNode = motionBlur(scenePass.getTextureNode('output'), scenePass.getTextureNode('velocity'), /* numSamples */ 16); // subtle: scale velocity by 0.5-1
```
WebGL: no built-in; use `AfterimagePass(damp)` (damp 0.9-0.97) for trails (`TAARenderPass` was removed in r188). Only apply to moving cameras/objects; motion blur on 60 fps content should be light (shutter 180 deg ~ 0.5).

### 3.6 God rays / volumetric light
WebGPU `godrays(depth, camera, light)` (light: `DirectionalLight` or `PointLight`, must cast shadow): props `raymarchSteps` (60), `density` (0.7), `maxDensity` (0.5), `distanceAttenuation` (2), `resolutionScale` 0.5. Denoise + blend with edge preservation:
```js
import { godrays } from 'three/addons/tsl/display/GodraysNode.js';
import { bilateralBlur } from 'three/addons/tsl/display/BilateralBlurNode.js';
import { depthAwareBlend } from 'three/addons/tsl/display/depthAwareBlend.js';
const g = godrays(depth, camera, light);
const blurred = bilateralBlur(g.getTextureNode());
rp.outputNode = depthAwareBlend(color, blurred.getTextureNode(), depth, camera, { blendColor: uniform(new THREE.Color(0xffe2b0)), edgeRadius: uniform(2), edgeStrength: uniform(2) });
```
Real volumetric lighting (shadowed fog beams, local lights) via `VolumeNodeMaterial` + `VolumetricLightingModel` (example `webgpu_volume_lighting`): box mesh on its own layer, `steps = 12`, `offsetNode = bayer16(screenCoordinate)` (dither), `scatteringNode` = density function, render with `pass(scene, camera, { depthBuffer:false })` + `setLayers`, `setResolutionScale(.25)`, `gaussianBlur` denoise, add to beauty: `scenePass.add(blurred.mul(intensity))`. Light must cast shadows and be on the volumetric layer. `webgpu_volume_lighting_rectarea`, `webgpu_volume_lighting_traa`.
WebGL: no core god-ray pass (example `webgl_postprocessing_godrays` uses third-party `postprocessing` + `godrays` packages). Cheap fake: additive cone/billboard mesh with gradient texture, `depthWrite:false`, or Sprite beams.

### 3.7 Film grain, vignette, chromatic aberration, sharpen
Subtle is professional: grain intensity 0.05-0.2, vignette darkness 0.3-0.6, CA 0.001-0.003. Apply after tone mapping.
WebGL:
```js
composer.addPass(new OutputPass());
composer.addPass(new FilmPass(0.2, false));                    // (intensity, grayscale)
const vig = new ShaderPass(VignetteShader); vig.uniforms.offset.value = 1.0; vig.uniforms.darkness.value = 1.1; composer.addPass(vig);
const ca  = new ShaderPass(RGBShiftShader); ca.uniforms.amount.value = 0.0015; composer.addPass(ca);
```
(`three/addons/shaders/VignetteShader.js`, `RGBShiftShader.js`, `FilmPass` from `postprocessing/FilmPass.js`.)
WebGPU (all in `three/addons/tsl/display/`): `film(inputNode, intensityNode, uvNode)`, `vignette(color, intensity = .4, smoothness = .5, coord)` (`three/addons/tsl/display/CRT.js`, with `scanlines`, `barrelUV`), `chromaticAberration(node, strength = 1, center, scale = 1.1)` (pass `center`, e.g. `vec2(0.5)`: its `null` default throws in r188), `sharpen(node, sharpness, denoise)`, `rgbShift(node, amount, angle)`, `dotScreen`, `sobel`, `bleach`, `sepia`, `scanlines`, `radialBlur`.
```js
rp.outputColorTransform = false;
let o = renderOutput(bloomed);
o = chromaticAberration(o, 0.6, vec2(0.5));   // center is required: the null default throws
o = vignette(o, 0.35, 0.5);       // exported by CRT.js
rp.outputNode = film(o, 0.15);
```
Dither final output to kill banding in smooth gradients (low-res gradient skies): add ±0.5/255 noise after output. WebGPU r188 has it built in: `renderer.dithering = true` (default `false`), or per call `renderOutput(node, toneMapping, outputColorSpace, true)`, or `dither(color)` from `three/tsl`. WebGL: `material.dithering = true`.

### 3.8 Lens flare
WebGL: `Lensflare` (`three/addons/objects/Lensflare.js`) attached to a light, occlusion-tested, cheap, sprites:
```js
const lf = new Lensflare();
lf.addElement(new LensflareElement(flare0, 700, 0, light.color));  // (texture, size px, distance 0..1, color)
lf.addElement(new LensflareElement(flare3, 60, 0.6));
lf.addElement(new LensflareElement(flare3, 120, 0.9));
light.add(lf);
```
`LensflareMesh` is the WebGPU variant (`three/addons/objects/LensflareMesh.js`). Post-process alternative (WebGPU): `lensflare(bloomNode, { threshold, ghostAttenuationFactor, ghostSpacing, ghostSamples, ghostTint, downSampleRatio })` + `gaussianBlur(flare, 8)`; `outputPass.add(bloomPass).add(blurPass)` (example `webgpu_postprocessing_lensflare`, uses `scene.environmentIntensity = 15`, emissive MRT). Use sparingly; anamorphic: `webgpu_postprocessing_anamorphic`.

### 3.9 Color grading LUT
See color file. WebGL `LUTPass` after `OutputPass`; WebGPU `lut3D(renderOutput(...), texture3D(lut), size, intensity)`.

### 3.10 Outline
WebGL `OutlinePass(resolution, scene, camera, selectedObjects)`: `edgeStrength 3`, `edgeGlow 0`, `edgeThickness 1`, `visibleEdgeColor`, `hiddenEdgeColor`, `pulsePeriod`, `usePatternTexture`, `downSampleRatio`. Place before OutputPass; follow with FXAA/SMAA.
WebGPU `outline(scene, camera, { selectedObjects, edgeGlow, edgeThickness })` returns `{ visibleEdge, hiddenEdge }`:
```js
const o = outline(scene, camera, { selectedObjects, edgeThickness: uniform(1), edgeGlow: uniform(0) });
const edges = o.visibleEdge.mul(uniform(new THREE.Color(0xffffff))).add(o.hiddenEdge.mul(uniform(new THREE.Color(0x4e3636)))).mul(3);
rp.outputNode = edges.add(scenePass);
```
Cheaper style outline: inverted-hull mesh, or `OutlineEffect` (legacy), `ToonOutlinePassNode`, `sobel`.

### 3.11 Afterimage, transitions, misc
`AfterimagePass(damp)` / `afterImage(node, damp)` (damp 0.96-0.99 trails); `RenderTransitionPass(sceneA, camA, sceneB, camB)` + `setTexture(mask)` / `transition(a, b, mixTexture, mixRatio, threshold, useTexture)`; `pixelationPass`, `RenderPixelatedPass`, `retroPass`, `HalftonePass`, `GlitchPass` for stylized.

## 4. Atmosphere
### Fog
Why: aerial perspective is the main depth cue outdoors; color it as the sky horizon.
```js
scene.fog = new THREE.Fog(0xcfe0ff, 50, 600);          // linear: near, far; cheap, artistic
scene.fog = new THREE.FogExp2(0xcfe0ff, 0.0025);       // exponential: density, plausible falloff; use 0.0005-0.01 depending on world scale
scene.background = scene.fog.color;                    // match horizon, else visible seam
material.fog = false;                                  // exclude (sky dome, UI)
```
Sky/background shaders and unlit `ShaderMaterial` need `fog: true` + fog chunks to receive fog. Fog color is linear working space like all Colors.
WebGPU TSL (Fog nodes in `three/tsl`; `scene.fogNode`):
```js
import { fog, rangeFogFactor, densityFogFactor, exponentialHeightFogFactor, uniform, color } from 'three/tsl';
scene.fogNode = fog(color(0xffdfc1), rangeFogFactor(10, 200));          // linear
scene.fogNode = fog(color(0xcfe0ff), densityFogFactor(0.01));           // exp
// height fog (thicker low, thins with altitude) - webgpu_fog_height
const density = uniform(0.04), height = uniform(2);
scene.fogNode = fog(color(0xffdfc1), exponentialHeightFogFactor(density, height));
scene.backgroundNode = color(0xffdfc1);
```
Custom per-material fog: `output` node mixing with `rangeFogFactor(reference('near','float',scene.fog), reference('far','float',scene.fog))` (see `webgpu_lights_sunlight`). Volumetric post fog: example `webgpu_postprocessing_fog` (3D-noise raymarch with `Loop`, SunLight).

### Sky
WebGL `Sky` (uniforms): `rayleigh` 3 (blue scatter; 0.5-4; high = deep blue, low = washed), `mieCoefficient` 0.025 (haze and glow near sun; 0.005 clear, 0.05 hazy), `mieDirectionalG` 0.7 (sun halo tightness 0-1), `sunPosition` (Vector3), `sunSize` 1, `cloudCoverage`, `cloudDensity`, `cloudElevation`, `showSunDisc`, `time`. r188: `turbidity` is deprecated and warns when set (multiply `mieCoefficient` by turbidity / 2 instead); new `mieDirectionalGSpread`, `mieColor`, `mieAlbedo`, `absorptionScale`, `absorptionColor` (planet presets in `webgl_shaders_sky`); `sky.dispose()`. Sun from angles:
```js
const sun = new THREE.Vector3().setFromSphericalCoords(1, THREE.MathUtils.degToRad(90 - elevation), THREE.MathUtils.degToRad(azimuth));
sky.material.uniforms.sunPosition.value.copy(sun);
renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 0.5; // 0.1-0.5: sky radiance is huge
```
WebGPU `SkyMesh`: same params as nodes: `sky.mieCoefficient.value = 0.0075; sky.rayleigh.value = 2; sky.sunPosition.value.copy(sun); sky.cloudCoverage.value; showSunDisc.value`. Bake to PMREM (`fromScene`) for lighting. r188: `sky.skyNode`, or `sky(directionNode)` from `SkyMesh.js`, samples the same sky by direction (e.g. as a `colorNode` when rendering an environment map). Examples `webgl_shaders_sky`, `webgpu_sky`.

### Ocean / water
WebGL `Water` (`three/addons/objects/Water.js`): options `{ textureWidth 512, textureHeight 512, waterNormals (RepeatWrapping), sunDirection, sunColor, waterColor 0x001e0f, distortionScale 3.7, fog: scene.fog !== undefined, alpha, time, clipBias, side }`; animate `water.material.uniforms.time.value += dt`; `sunDirection.value.copy(sun).normalize()`. Reflects the scene via an internal mirror pass; add bloom lightly; `water.dispose()` (r188). `Water2` (WebGL flow-map water) was removed in r188.
WebGPU `WaterMesh` (`objects/WaterMesh.js`, options `resolutionScale 0.5, waterNormals, alpha, size, sunColor, sunDirection, waterColor, distortionScale`; nodes `distortionScale.value`, `size.value`, `waterColor.value`) and `Water2Mesh` (flow-map water, `webgpu_water`). Backdrop-based stylized water: `webgpu_backdrop_water`. Examples `webgl_shaders_ocean`, `webgpu_ocean`.

### Reflections
- Planar (mirror, glossy floor): WebGL `Reflector` (`geometry, { color 0x7F7F7F, textureWidth/Height 512, clipBias, multisample 4 }`), `reflector.getRenderTarget()`; costs a second scene render; lower size for blurry floors. Pair with roughness-blurred floor layer. WebGPU: `reflector({ resolutionScale: 0.2, bounces, generateMipmaps, depth })`, add `reflection.target` to the mesh, use as `colorNode`/mix input; blur with `gaussianBlur` for rough floors (`webgpu_reflection`, `webgpu_reflection_blurred`, `webgpu_reflection_roughness`, `webgpu_mirror`).
- Dynamic cube: `CubeCamera(near, far, new THREE.WebGLCubeRenderTarget(256))`, `cubeCamera.update(renderer, scene)` (hide the object first); assign `material.envMap = cubeRenderTarget.texture`; update every N frames. `LightProbeGenerator` is deprecated in r188 and returns an empty `LightProbe`; for baked GI use `LightProbeGridWebGL` (PBR file).
- Screen-space: SSR (3.3, `WebGPURenderer` only since r188). Static: env map + reflection probes.

### Refraction and backdrop
- Physical: `MeshPhysicalMaterial.transmission` (PBR file); `renderer.transmissionResolutionScale` (WebGL).
- WebGPU `backdropNode` / `backdropAlphaNode` on node materials sample the already-rendered scene behind the surface (like transmission, but fully programmable):
```js
import { viewportSharedTexture, viewportSafeUV, screenUV, grayscale, saturation, float } from 'three/tsl';
const m = new THREE.MeshBasicNodeMaterial({ transparent: true });
m.backdropNode = saturation(viewportSharedTexture().rgb, 10);           // post-filter whatever is behind
m.backdropNode = viewportSharedTexture(viewportSafeUV(screenUV.add(distortion))).rgb; // refraction
m.backdropAlphaNode = float(0.5);
```
(`webgpu_backdrop`, `webgpu_backdrop_area`, `webgpu_refraction`.) WebGL: `Refractor` and `WaterRefractionShader` were removed in r188; use `transmission`. Frosted glass: transmission + roughness 0.3-0.6.

### Particles, sprites, soft particles
Sprites (`Sprite` + `SpriteMaterial`) camera-facing; `depthWrite:false`, `transparent:true`, additive for fire/sparks, normal blending with premultiplied alpha for smoke. Hard intersections with geometry look cheap: fade by scene depth.
WebGPU `SpriteNodeMaterial` + `softParticles`:
```js
import { softParticles } from 'three/addons/tsl/utils/SoftParticles.js';
mat.opacityNode = softParticles({ opacity: baseOpacity, distance: 1, contrast: 2 }); // fades over `distance` world units against opaque depth; viewportDepth default viewportDepthTexture()
mat.depthWrite = false;
```
Example `webgpu_particles_soft`; instanced: `Sprite.count`; also `webgpu_tsl_vfx_flames`, `_linkedparticles`, `_tornado`. WebGL: soft fade via custom shader reading a depth texture, or keep particles away from surfaces. Order: `renderOrder`, sorting.

### Volumes and clouds
`VolumeNodeMaterial` (`steps` 25, `offsetNode` dithering, `scatteringNode`) raymarches inside a box; `RaymarchingBox(steps, ({positionRay}) => ...)` helper (`three/addons/tsl/utils/Raymarching.js`) with a 3D noise `Data3DTexture`/`texture3D` (`ImprovedNoise`) for clouds (`webgpu_volume_cloud`, `webgpu_volume_perlin`, `webgpu_volume_fire`, `webgpu_volume_caustics`). WebGL: `webgl_volume_cloud`, `webgl_volume_perlin` (`VolumeShader`). Clouds in the sky dome: `Sky`/`SkyMesh` `cloudCoverage` 0.3-0.5, `cloudDensity` 0.4-0.6, `cloudElevation` 0.5. Layered billboards (`Sprite` with soft particles) are the cheap game option.

## 5. Cinematic look checklist (impact per effort)
1. Correct color pipeline + tone mapping (`AgX`/`ACES`/`Neutral`), exposure tuned. Effort: minutes. Impact: huge.
2. HDR environment (or `RoomEnvironment`) + proper PBR values. 
3. Shadows fitted, `normalBias`, soft `radius`, shadow `intensity` < 1.
4. MSAA / TAA, pixelRatio min(dpr,2), anisotropy 16.
5. AO for contact depth (GTAO on WebGPU; baked AO and contact shadows on WebGL).
6. Bloom restricted to emissives/sun (threshold ~0.9, strength 0.2-0.6).
7. Atmosphere: fog colored like the horizon; height fog; sky.
8. Light design: key/fill/rim, warm vs cool, light color variation.
9. Depth of field (subtle) for hero shots; lens flare on strong sources only.
10. Color grade (LUT intensity 0.4-0.8), vignette 0.3, grain 0.1, chromatic aberration 0.001. Final polish.
11. Reflections on floors (Reflector/SSR), bevels, roughness variation, decals.
12. Motion: camera easing, motion blur (WebGPU), eye adaptation (animate exposure).

## 6. Stack A: realistic product
WebGL:
```js
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.toneMapping = THREE.NeutralToneMapping; renderer.shadowMap.enabled = true;
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
const rt = new THREE.WebGLRenderTarget(w * pr, h * pr, { type: THREE.HalfFloatType, samples: 4 });
const composer = new EffectComposer(renderer, rt); composer.setPixelRatio(pr); composer.setSize(w, h);
composer.addPass(new RenderPass(scene, camera));                 // no AO pass on WebGL since r188: baked aoMap + contact shadow
composer.addPass(new BokehPass(scene, camera, { focus: dist, aperture: 0.0003, maxblur: 0.006 })); // optional
composer.addPass(new UnrealBloomPass(new THREE.Vector2(w, h), 0.15, 0.4, 1.0));
composer.addPass(new OutputPass());
```
WebGPU:
```js
renderer.toneMapping = THREE.NeutralToneMapping;
const pre = pass(scene, camera, { type: THREE.UnsignedByteType, samples: 0 }); pre.setMRT(mrt({ output: packNormalToRGB(normalView), velocity })); // samples 0: TRAA needs single-sample depth
pre.getTexture('velocity').type = THREE.HalfFloatType;
const nrm = sample(uv => unpackRGBToNormal(pre.getTextureNode().sample(uv)));
const depth = pre.getTextureNode('depth');
const g = ao(depth, nrm, camera); g.resolutionScale = 0.5; g.useTemporalFiltering = true; g.scale.value = 1.5;
const main = pass(scene, camera); main.contextNode = builtinAOContext(g.getTextureNode().sample(screenUV).r);
const col = main.getTextureNode('output');
rp.outputNode = traa(col.add(bloom(col, 0.15, 0.4, 1.0)), depth, pre.getTextureNode('velocity'), camera);
```

## 7. Stack B: stylized / game
Goal: cheap, readable. `NoToneMapping` or `Neutral`, flat/toon light, outlines, strong bloom, no AO/SSR.
WebGL:
```js
renderer.toneMapping = THREE.NoToneMapping;
const composer = new EffectComposer(renderer, new THREE.WebGLRenderTarget(w*pr, h*pr, { type: THREE.HalfFloatType, samples: 4 }));
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new OutlinePass(new THREE.Vector2(w, h), scene, camera, selected));
composer.addPass(new UnrealBloomPass(new THREE.Vector2(w, h), 0.8, 0.5, 0.85));
composer.addPass(new OutputPass());
composer.addPass(new FXAAPass()); // cheap if MSAA target not used
```
WebGPU:
```js
const sp = pass(scene, camera);
const col = sp.getTextureNode('output');
const o = outline(scene, camera, { selectedObjects });
const edges = o.visibleEdge.mul(uniform(new THREE.Color(0x000000))).mul(3);   // dark ink lines
rp.outputColorTransform = false;
rp.outputNode = fxaa(renderOutput(col.add(bloom(col, 0.8, 0.5, 0.85)).sub(edges)));
```
Other stylized tools: `pixelationPass`, `posterize`, `dotScreen`, `sobel`, `retroPass`, `scanlines`; toon: `MeshToonMaterial` with `gradientMap` (`NearestFilter`, no mipmaps).

## 8. Stack C: cinematic exterior
WebGL:
```js
renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 0.5; renderer.shadowMap.enabled = true;
scene.fog = new THREE.Fog(0xcfe0ff, 300, 4000);
// Sky + sun + CSM (see shadows file) + env from sky PMREM
const composer = new EffectComposer(renderer, new THREE.WebGLRenderTarget(w*pr, h*pr, { type: THREE.HalfFloatType, samples: 4 })); // MSAA; TAARenderPass and the AO passes were removed in r188
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new UnrealBloomPass(new THREE.Vector2(w, h), 0.25, 0.5, 0.9));
composer.addPass(new OutputPass());
composer.addPass(lutPass);                                // LUTPass, intensity 0.6
composer.addPass(new FilmPass(0.12, false));
composer.addPass(vignetteShaderPass);
```
WebGPU:
```js
renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 0.6;
scene.fogNode = fog(color(0xcfe0ff), exponentialHeightFogFactor(uniform(0.004), uniform(30)));
const sp = pass(scene, camera, { samples: 0 });    // TRAA needs single-sample depth
sp.setMRT(mrt({ output, velocity }));
const col = sp.getTextureNode('output'), depth = sp.getTextureNode('depth');
const gr = godrays(depth, camera, sunLight);       // sunLight: DirectionalLight casting shadows (SunLight is not in the godrays type list)
let img = depthAwareBlend(col, bilateralBlur(gr.getTextureNode()).getTextureNode(), depth, camera, { blendColor: uniform(new THREE.Color(0xffe2b0)), edgeRadius: uniform(2), edgeStrength: uniform(2) });
img = dof(img, sp.getViewZNode(), uniform(80), uniform(40), uniform(2));       // subtle
img = img.add(bloom(img, 0.25, 0.5, 0.9));
img = traa(img, depth, sp.getTextureNode('velocity'), camera);
rp.outputColorTransform = false;
let out = renderOutput(img);
out = lut3D(out, texture3D(lut.texture3D), lut.texture3D.image.width, uniform(0.6));
out = vignette(out, 0.3, 0.5);
rp.outputNode = film(out, 0.1);
```
(Expensive: drop DoF/godrays on laptops; `resolutionScale 0.5` on AO/godrays/bloom.)

## 9. Performance notes
- Post cost scales with pixels: cap `pixelRatio` at 2 (1.5 on mobile); render AO/SSR/godrays at half resolution (`resolutionScale`); bloom mip chain is cheap.
- Each composer pass is a full-screen read/write; merge cheap color effects into one custom `ShaderPass`. WebGPU `RenderPipeline` fuses node chains.
- HalfFloat everywhere in linear stages; 8-bit for packed normals.
- Resize: recreate/resize on `resize`; dispose old `RenderTarget`s/passes (`pass.dispose()`).
- Profile with `renderer.info` (WebGL) / Inspector (WebGPU: `renderer.inspector = new Inspector()`), then cut by cost/benefit.

## 10. See also
- API (`../threejs/references/api/<Name>.md`): `EffectComposer`, `RenderPass`, `OutputPass`, `ShaderPass`, `UnrealBloomPass`, `BokehPass`, `FXAAPass`, `SMAAPass`, `SSAARenderPass`, `OutlinePass`, `LUTPass`, `FilmPass`, `AfterimagePass`, `RenderTransitionPass`, `RenderPipeline`, `PostProcessing` (deprecated), `PassNode`, `MRTNode`, `RenderOutputNode`, `BloomNode`, `GTAONode`, `SSAONode`, `SSRNode`, `ReprojectedBeautyNode`, `SSGINode`, `DepthOfFieldNode`, `TRAANode`, `FXAANode`, `SMAANode`, `FilmNode`, `GodraysNode`, `LensflareNode`, `Lut3DNode`, `OutlineNode`, `DenoiseNode`, `VolumeNodeMaterial`, `VolumetricLightingModel`, `module-SoftParticles`, `Sky`, `SkyMesh`, `SkyNode`, `Water`, `WaterMesh`, `Reflector`, `ReflectorNode`, `Lensflare`, `LensflareElement`, `LensflareMesh`, `Fog`, `FogExp2`, `Sprite`, `SpriteNodeMaterial`, `CubeCamera`, `module-VignetteShader`, `module-RGBShiftShader`, `module-VignetteShader`
- Examples: `webgl_postprocessing_unreal_bloom`, `_unreal_bloom_selective`, `_effects`, `_dof`, `_dof2`, `_outline`, `_afterimage`, `_transition`, `_masking`, `_3dlut`, `_ssaa`, `webgpu_postprocessing_bloom`, `_bloom_emissive`, `_bloom_selective`, `_ao`, `_ssr_mirror`, `_ssr_stochastic`, `_ssr_animation`, `_ssgi`, `_dof`, `_motion_blur`, `_godrays`, `_lensflare`, `_ca`, `_outline`, `_3dlut`, `_traa`, `_fog`, `webgpu_volume_lighting`, `webgpu_volume_cloud`, `webgpu_fog_height`, `webgpu_sky`, `webgpu_ocean`, `webgpu_water`, `webgpu_reflection`, `webgpu_backdrop`, `webgpu_particles_soft`, `webgl_shaders_sky`, `webgl_shaders_ocean`, `webgl_lensflares`, `webgl_mirror`
- Manual: https://threejs.org/manual/en/post-processing , https://threejs.org/manual/en/how-to-use-post-processing , https://threejs.org/manual/en/webgpu-postprocessing , https://threejs.org/manual/en/fog
