[umt](../wiki/globals) / removePrototypeMap

# Function: removePrototypeMap()

> **removePrototypeMap**\<`T`\>(`objects`): `Omit`\<`T`, `"__proto__"` \| `"constructor"` \| `"prototype"`\>[]

Defined in: [Object/removePrototypeMap.ts:11](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Object/removePrototypeMap.ts#L11)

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
