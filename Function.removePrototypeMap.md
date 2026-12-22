[umt](../wiki/globals) / removePrototypeMap

# Function: removePrototypeMap()

> **removePrototypeMap**\<`T`\>(`objects`): `Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>[]

Defined in: [Object/removePrototypeMap.ts:11](https://github.com/riya-amemiya/UMT/blob/9373add8dada5d5cfd8ecb7eadc789a24f8a5817/package/main/src/Object/removePrototypeMap.ts#L11)

Creates a new array of objects with prototype polluting properties removed
from each item.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### objects

readonly `T`[]

The objects to remove the prototype polluting properties
from.

## Returns

`Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>[]

A new array with shallowly sanitized objects.
