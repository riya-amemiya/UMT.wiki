[umt](../wiki/globals) / removePrototypeMapDeep

# Function: removePrototypeMapDeep()

> **removePrototypeMapDeep**\<`T`\>(`objects`): `T`[]

Defined in: [Object/removePrototypeMapDeep.ts:11](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Object/removePrototypeMapDeep.ts#L11)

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
