# Builtin Context

(TSL Guide section: Context Flow > Builtin Context)

TSL provides pre-built context helpers such as **`builtinAOContext()`**, **`builtinShadowContext()`**, **`builtinIndirectDiffuseContext()`** and **`builtinIndirectSpecularContext()`** to quickly modify ambient occlusion, shadows and indirect lighting across a material or node sub-graph without manually writing custom context handler objects. They are typically assigned to `pass.contextNode` to feed screen-space effects such as SSAO, SSGI and SSR back into the lighting of the scene.

::: api builtinAOContext( aoNode, node? ) : ContextNode - Intercepts `getAO` to modulate ambient occlusion for non-transparent materials by `aoNode`.
- **aoNode**: `Node` - The ambient occlusion node to multiply.
- **node**: `Node` - (Optional) Node expression to wrap with this AO context. Defaults to `null`.
:::

::: api .builtinAOContext( aoNode ) : ContextNode - Method chaining helper to wrap the current node expression with a built-in AO context. :::

::: api builtinShadowContext( shadowNode, light, node? ) : ContextNode - Intercepts `getShadow` to modulate the shadow color of a specific light by `shadowNode`.
- **shadowNode**: `Node` - The shadow modulation node.
- **light**: `Light` - The target light whose shadow should be modulated.
- **node**: `Node` - (Optional) Node expression to wrap with this shadow context. Defaults to `null`.
:::

::: api .builtinShadowContext( shadowNode, light ) : ContextNode - Method chaining helper to wrap the current node expression with a built-in shadow context. :::

::: api builtinIndirectDiffuseContext( diffuseNode, node? ) : ContextNode - Adds indirect diffuse lighting, e.g. global illumination, to the materials. The materials add the irradiance as is, without applying occlusion, and scale their own occluded irradiance by one minus the coverage. Materials with `transparent` enabled are skipped.
- **diffuseNode**: `vec4` - The indirect diffuse irradiance in RGB and its coverage in alpha.
- **node**: `Node` - (Optional) Node expression to wrap with this context. Defaults to `null`.
:::

::: api .builtinIndirectDiffuseContext( diffuseNode ) : ContextNode - Method chaining helper to wrap the current node expression with a built-in indirect diffuse context. :::

::: api builtinIndirectSpecularContext( specularNode, node? ) : ContextNode - Adds indirect specular lighting, e.g. screen-space reflections, to the materials. The materials add the radiance as is and scale their own radiance by one minus the coverage, then shade the sum with their BRDF. Materials with `transparent` enabled are skipped.
- **specularNode**: `vec4` - The indirect specular radiance in RGB and its coverage in alpha.
- **node**: `Node` - (Optional) Node expression to wrap with this context. Defaults to `null`.
:::

::: api .builtinIndirectSpecularContext( specularNode ) : ContextNode - Method chaining helper to wrap the current node expression with a built-in indirect specular context. :::

### Example

```js
import { builtinAOContext } from 'three/tsl';

// Modulate global ambient occlusion and shadow for the material
myPass.contextNode = builtinAOContext( screenSpaceAO ).builtinShadowContext( screenSpaceShadow, dirLight );
```

```js
import { builtinIndirectDiffuseContext, builtinIndirectSpecularContext, vec4, screenUV } from 'three/tsl';

// SSGI: irradiance in RGB, the coverage of the AO in alpha
const giContext = builtinIndirectDiffuseContext( vec4( gi.sample( screenUV ).rgb.mul( Math.PI ), ao.sample( screenUV ).r.oneMinus() ) );

// SSR: reflected radiance in RGB, the coverage of the hits in alpha
const ssrContext = builtinIndirectSpecularContext( ssr.sample( screenUV ) );

beautyPass.contextNode = giContext;
```
