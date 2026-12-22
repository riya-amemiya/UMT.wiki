[umt](../wiki/globals) / removePrototypeDeep

# Function: removePrototypeDeep()

> **removePrototypeDeep**\<`T`\>(`object`): `T`

Defined in: [Object/removePrototypeDeep.ts:13](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/Object/removePrototypeDeep.ts#L13)

Creates a new object with the same properties as the given object, but with
the prototype polluting properties removed recursively.
("__proto__", "constructor", "prototype" are excluded from nested objects
and objects inside arrays)

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### object

`T`

The object to remove the prototype polluting properties from.

## Returns

`T`

A new object with the prototype polluting properties removed
recursively.
