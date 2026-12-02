[umt](../wiki/globals) / ObjectShapeProperties

# Type Alias: ObjectShapeProperties\<T\>

> **ObjectShapeProperties**\<`T`\> = `{ [key in keyof T]: ValidateType<ReturnType<T[key]>["type"]> }`

Defined in: [Validate/object/core.ts:34](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/object/core.ts#L34)

Resolved property map produced by applying `ValidateType` to every shape
entry. Each property maps a `ValidateType` tag (such as `"string"`,
`"number"`) back to the runtime type expected at that key.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
