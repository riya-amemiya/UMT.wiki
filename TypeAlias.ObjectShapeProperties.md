[umt](../wiki/globals) / ObjectShapeProperties

# Type Alias: ObjectShapeProperties\<T\>

> **ObjectShapeProperties**\<`T`\> = `{ [key in keyof T]: ValidateType<ReturnType<T[key]>["type"]> }`

Defined in: [Validate/object/core.ts:33](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/Validate/object/core.ts#L33)

Resolved property map produced by applying `ValidateType` to every shape
entry. Each property maps a `ValidateType` tag (such as `"string"`,
`"number"`) back to the runtime type expected at that key.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
