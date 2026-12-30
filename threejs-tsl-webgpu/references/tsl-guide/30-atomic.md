# Atomic

(TSL Guide section: Lifecycle > Atomic)

Atomic operations in TSL allow performing synchronization-safe read-modify-write operations on GPU memory. In WebGPU, atomic operations are performed on elements of storage buffers or workgroup memory declared as atomic variables.

To create an atomic storage buffer in TSL, you declare a `storage()` node and chain the `.toAtomic()` method on it.

Example:

```js
import * as THREE from 'three';
import { storage, atomicAdd } from 'three/tsl';

// 1. Create a storage buffer attribute (e.g., 1 unsigned integer for a counter)
const counterAttr = new THREE.StorageBufferAttribute( new Uint32Array( [ 0 ] ), 1 );

// 2. Define the storage buffer in TSL and mark it as atomic
const counter = storage( counterAttr, 'uint' ).toAtomic();

// 3. Perform an atomic add operation in your shader (increments the counter and returns the previous value)
const previousValue = atomicAdd( counter.element( 0 ), 1 );
```

### Functions

All atomic functions take a pointer to an atomic variable, such as an element of an atomic storage buffer, a member of an atomic struct or an element of an atomic `workgroupArray()`. `atomicLoad()` returns the stored value, `atomicStore()` returns nothing, and the other functions return the value stored before the operation.

::: api atomicLoad( pointer ) : Node - Loads the value stored in the atomic variable. :::

::: api atomicStore( pointer, value ) : void - Stores a value in the atomic variable. :::

::: api atomicAdd( pointer, value ) : Node - Adds a value to the atomic variable. :::

::: api atomicSub( pointer, value ) : Node - Subtracts a value from the atomic variable. :::

::: api atomicMax( pointer, value ) : Node - Stores the maximum between the atomic variable and a value. :::

::: api atomicMin( pointer, value ) : Node - Stores the minimum between the atomic variable and a value. :::

::: api atomicAnd( pointer, value ) : Node - Stores the bitwise AND of the atomic variable and a value. :::

::: api atomicOr( pointer, value ) : Node - Stores the bitwise OR of the atomic variable and a value. :::

::: api atomicXor( pointer, value ) : Node - Stores the bitwise XOR of the atomic variable and a value. :::

::: api atomicExchange( pointer, value ) : Node - Stores a value in the atomic variable and returns the original value. :::

```js
// Claim a slot: write the new value and get the previous one in a single operation
const previousOwner = atomicExchange( owners.element( cellIndex ), instanceIndex );
```

> AI: `atomicExchange()` was added in r188. Use it instead of an `atomicLoad()` followed by an `atomicStore()`, since another invocation can modify the value between the two calls.
