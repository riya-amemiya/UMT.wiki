[umt](../wiki/globals) / InferObject

# Type Alias: InferObject\<T\>

> **InferObject**\<`T`\> = `{ [key in keyof PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>]: PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>[key] }`

Defined in: [Validate/object/core.ts:43](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Validate/object/core.ts#L43)

Inferred object type produced by `object()`. Splits the property map into
required and optional halves via `PickPartial` + `OptionalKeys` so optional
properties surface with `?:` in the resulting type.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
