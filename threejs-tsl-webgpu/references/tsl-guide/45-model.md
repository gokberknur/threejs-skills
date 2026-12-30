# Model

(TSL Guide section: Accessors > Model)

Model nodes provide access to the object's transformation matrices, scale, position, and orientation properties. These are crucial for converting coordinates from local to world space, and adjusting material properties dynamically based on the object's physical transform in the scene.

<code name="modelExample" default="true">Pulsing Energy Ripples</code>

::: api modelDirection : vec3 - Direction of the model. :::

::: api modelViewMatrix : mat4 - View-space matrix of the model. :::

::: api modelNormalMatrix : mat3 - View-space matrix of the model. :::

::: api modelWorldMatrix : mat4 - World-space matrix of the model. :::

::: api modelPosition : vec3 - Position of the model. :::

::: api modelScale : vec3 - Scale of the model. :::

::: api modelViewPosition : vec3 - View-space position of the model. :::

::: api modelWorldMatrixInverse : mat4 - Inverse world matrix of the model. :::

::: api highpModelViewMatrix : mat4 - View-space matrix of the model computed on CPU using 64-bit. :::

::: api highpModelNormalViewMatrix : mat3 - View-space normal matrix of the model computed on CPU using 64-bit. :::

```tsl modelExample
import 'scenes/shaderball';
import { positionWorld, modelPosition, time, color } from 'three/tsl';

// Calculate the world-space vector from the model's center pivot
const localOffset = positionWorld.sub( modelPosition );

// Get the distance from the center of the model
const distance = localOffset.length();

// Create animated concentric wave ripples expanding from the model's center
const wave = distance.sub( time.mul( .3 ) ).mul( 7.0 );
const ripple = wave.sin().abs().oneMinus().pow( 3.0 ); // Soft, high-contrast glow bands

// Mix a sleek dark metallic blue with glowing neon energy ripples
model.material.colorNode = ripple.mix( color( 0x050c18 ), color( 0xffaa00 ) );
```

### Level of Detail Transition

With `lod.transition = true`, adjacent levels of a `LOD` crossfade instead of switching at once: the `hysteresis` of a level, a fraction of its distance, becomes the band before that distance over which it fades in while the previous level fades out. Both levels are drawn in the band, and their materials blend them with `lodTransition` or `lodDither()`.

::: api lodTransition : float - Opacity of the level of detail drawn by the current object, from `0` to `1`. The opacities of the two levels in a transition add up to `1`. `1` for objects outside of a `LOD` and levels drawn alone. :::

::: api lodDither( noise? ) : bool - Returns whether the current fragment is drawn during a transition, a screen-door mask without blending. The masks of the two levels are complementary, so every pixel is drawn by one of them.
- **noise**: `float` - (Optional) The threshold of the fragment in `[0, 1)`, the same for both levels. Defaults to `interleavedGradientNoise( screenCoordinate )`.
:::

::: api lodTransitionState : float - Crossfade state of the level of the nearest `LOD` above the object: the progress of the transition when the level fades in, the progress minus one when it fades out, and `1` when it is drawn alone. :::

```js
import * as THREE from 'three/webgpu';
import { lodDither } from 'three/tsl';

statueMaterial.maskNode = lodDither();
impostorMaterial.maskNode = lodDither();

const lod = new THREE.LOD();
lod.transition = true;
lod.addLevel( statue, 0 );
lod.addLevel( impostor, 50, 0.2 ); // crossfade from 40 to 50 units: the hysteresis is a fraction of the distance
```
