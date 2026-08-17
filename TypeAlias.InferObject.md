[umt](../wiki/globals) / InferObject

# Type Alias: InferObject\<T\>

> **InferObject**\<`T`\> = `{ [key in keyof PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>]: PickPartial<ObjectShapeProperties<T>, OptionalKeys<ObjectShapeProperties<T>>>[key] }`

Defined in: [Validate/object/core.ts:42](https://github.com/riya-amemiya/UMT/blob/d121eea5ae51eeaad6cdf6724f880fa7fedf6758/package/main/src/Validate/object/core.ts#L42)

Inferred object type produced by `object()`. Splits the property map into
required and optional halves via `PickPartial` + `OptionalKeys` so optional
properties surface with `?:` in the resulting type.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
