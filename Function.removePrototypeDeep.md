[umt](../wiki/globals) / removePrototypeDeep

# Function: removePrototypeDeep()

> **removePrototypeDeep**\<`T`\>(`object`): `T`

Defined in: [Object/removePrototypeDeep.ts:13](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/Object/removePrototypeDeep.ts#L13)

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
