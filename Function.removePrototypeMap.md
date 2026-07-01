[umt](../wiki/globals) / removePrototypeMap

# Function: removePrototypeMap()

> **removePrototypeMap**\<`T`\>(`objects`): `Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>[]

Defined in: [Object/removePrototypeMap.ts:11](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Object/removePrototypeMap.ts#L11)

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
