[umt](../wiki/globals) / removePrototypeMapDeep

# Function: removePrototypeMapDeep()

> **removePrototypeMapDeep**\<`T`\>(`objects`): `T`[]

Defined in: [Object/removePrototypeMapDeep.ts:11](https://github.com/riya-amemiya/UMT/blob/a160d05eeef70c7ac2dcd62189e7bf0a95cc6ea8/package/main/src/Object/removePrototypeMapDeep.ts#L11)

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
