# Variables

(TSL Guide section: Syntax > Variables)

TSL allows creating explicit shader variables and constants to store intermediate calculation results, assist in debugging, or optimize shader graphs manually.

### Chainable Methods

::: api .toVar( name?, addressSpace? )
- **name**: `string` - (Optional) Name of the variable in the shader. Defaults to `null`.
- **addressSpace**: `'private'` - (Optional) Declares the variable in module scope, outside of the shader's main function. Defaults to `null`, in which case the node system defines where the variable is declared.
:::

::: api .toConst( name? )
- **name**: `string` - (Optional) Name of the constant in the shader. Defaults to `null`.
:::

### Var and Const

Direct functions create variables or constants explicitly by taking a TSL node as their first argument.

> Note: Notice here `Var` and `Const` are capitalized.

::: api Var( node, name?, addressSpace? )
- **node**: `Node` - TSL node or expression to initialize the variable with.
- **name**: `string` - (Optional) Name of the variable in the shader. Defaults to `null`.
- **addressSpace**: `'private'` - (Optional) Declares the variable in module scope. Defaults to `null`.
:::

<code name="varyingPropertyExample">Varying property example</code>

::: api Const( node, name? )
- **node**: `Node` - TSL node or expression to initialize the constant with.
- **name**: `string` - (Optional) Name of the constant in the shader. Defaults to `null`.
:::

The name is optional; if set to `null`, the node system will generate one automatically.

Creating a variable or constant can help optimize the shader graph manually or assist in debugging.

```tsl
import 'scenes/shaderball';
import * as THREE from 'three';
import { texture, uv } from 'three/tsl';

// Load texture
const map = new THREE.TextureLoader().load( '../examples/textures/uv_grid_opengl.jpg' );
map.wrapS = THREE.RepeatWrapping;
map.wrapT = THREE.RepeatWrapping;

// Create a variable in TSL
// .debug() will show the node in the console
const uvScaled = uv().mul( 5 ).toVar( 'myVar' ).debug();

// Sample the texture using the scaled UV variable
model.material.colorNode = texture( map, uvScaled );
```

> IA: When the `NodeBuilder` encounters issues generating the optimal shader structure or variable optimizations, `.toVar()` can help by explicitly declaring a variable in the shader scope rather than relying on automatic generation. While not recommended for common use (since TSL manages variables automatically), it is an effective tool for debugging: you can assign a custom name like `.toVar( 'debugVal' )` and inspect the generated variable directly in the compiled WGSL / GLSL output.

> AI: `VarIntent()` and `.toVarIntent()` were removed in r187. Nodes are now their own variable intents: TSL declares a variable automatically when a node is reused or assigned, so remove these calls and use `.toVar()` only when an explicit variable is needed. For custom node extensions, `nodeProxyIntent()` and `nodeObjectIntent()` were replaced by `nodeProxyAssignable()` and `nodeObjectAssignable()`.
