# Timer

(TSL Guide section: Utilities > Timer)

Timer nodes allow accessing the elapsed time and the delta time of the current frame in seconds. These nodes are useful for driving procedural animations, physics simulations in compute shaders, and dynamic visual effects.

<code name="timeExample" default="true">Time</code>

::: api time : float - Represents the elapsed time in seconds. :::

::: api deltaTime : float - Represents the delta time in seconds. :::

By default, the renderer starts a new frame on each tick of its animation loop, which updates `time`, `deltaTime` and the nodes with frame events. To render offline at a fixed frame rate or render multiple subframes per animation frame, disable `frameAutoUpdate` and update the frame manually:

::: api renderer.frameAutoUpdate : boolean - Whether the renderer starts a new frame automatically in its animation loop. Defaults to `true`. :::

::: api renderer.updateFrame( deltaTime? ) : void - Finishes the current frame and starts a new one. Call it once per frame when `frameAutoUpdate` is `false`.
- **deltaTime**: `number` - (Optional) The delta time in seconds. Defaults to the elapsed time since the last frame update.
:::

```js
// Render a video at a fixed rate of 30 frames per second
renderer.frameAutoUpdate = false;

for ( let i = 0; i < frameCount; i ++ ) {

	renderer.updateFrame( 1 / 30 );
	renderer.render( scene, camera );

}
```

```tsl timeExample
import 'scenes/shaderball';
import { positionLocal, time, color } from 'three/tsl';

// Continuous pulsing wave driven by elapsed time
const wave = positionLocal.y.mul( 4.0 ).add( time.mul( 2.0 ) ).sin().mul( 0.5 ).add( 0.5 );

// Interpolate colors based on wave intensity
const baseColor = color( 0x050c1a );
const glowColor = color( 0x00f0ff );

model.material.colorNode = wave.mix( baseColor, glowColor );
model.material.roughness = 0.25;
model.material.metalness = 0.75;
```
