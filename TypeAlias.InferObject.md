[umt](../wiki/globals) / InferObject

# Type Alias: InferObject\<T\>

> **InferObject**\<`T`\> = `{ [key in keyof PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>]: PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>[key] }`

Defined in: [Validate/object/core.ts:42](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Validate/object/core.ts#L42)

Inferred object type produced by `object()`. Splits the property map into
required and optional halves via `PickPartial` + `OptionalKeys` so optional
properties surface with `?:` in the resulting type.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
