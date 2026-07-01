[umt](../wiki/globals) / removePrototypeMapDeep

# Function: removePrototypeMapDeep()

> **removePrototypeMapDeep**\<`T`\>(`objects`): `T`[]

Defined in: [Object/removePrototypeMapDeep.ts:11](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Object/removePrototypeMapDeep.ts#L11)

Creates a new array of objects with prototype polluting properties removed
recursively from each item.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### objects

readonly `T`[]

The objects to remove the prototype polluting properties
from recursively.

## Returns

`T`[]

A new array with deeply sanitized objects.
