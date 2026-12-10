[umt](../wiki/globals) / ObjectShapeProperties

# Type Alias: ObjectShapeProperties\<T\>

> **ObjectShapeProperties**\<`T`\> = `{ [key in keyof T]: ValidateType<ReturnType<T[key]>["type"]> }`

Defined in: [Validate/object/core.ts:34](https://github.com/riya-amemiya/UMT/blob/8e2be4c7d047042084cfd2d2032116dc859136e7/package/main/src/Validate/object/core.ts#L34)

Resolved property map produced by applying `ValidateType` to every shape
entry. Each property maps a `ValidateType` tag (such as `"string"`,
`"number"`) back to the runtime type expected at that key.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
