[umt](../wiki/globals) / removePrototypeMap

# Function: removePrototypeMap()

> **removePrototypeMap**\<`T`\>(`objects`): `Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>[]

Defined in: [Object/removePrototypeMap.ts:11](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/Object/removePrototypeMap.ts#L11)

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
