[umt](../wiki/globals) / ObjectShapeProperties

# Type Alias: ObjectShapeProperties\<T\>

> **ObjectShapeProperties**\<`T`\> = `{ [key in keyof T]: ValidateType<ReturnType<T[key]>["type"]> }`

Defined in: [Validate/object/core.ts:34](https://github.com/riya-amemiya/UMT/blob/3de0ccafd073619618fe6c856f898d4663886442/package/main/src/Validate/object/core.ts#L34)

Resolved property map produced by applying `ValidateType` to every shape
entry. Each property maps a `ValidateType` tag (such as `"string"`,
`"number"`) back to the runtime type expected at that key.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
