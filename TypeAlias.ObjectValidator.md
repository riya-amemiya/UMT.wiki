[umt](../wiki/globals) / ObjectValidator

# Type Alias: ObjectValidator\<T\>

> **ObjectValidator**\<`T`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\> & `object`

Defined in: [Validate/object/core.ts:57](https://github.com/riya-amemiya/UMT/blob/fdbff92e6d668ebdc7879d383123d32f06ddbfef/package/main/src/Validate/object/core.ts#L57)

Object validator augmented with the original `shape` map. The shape map is
exposed so derived helpers such as `pick()`, `omit()`, `partial()`, and
`required()` can compose new object validators from existing ones.

## Type Declaration

### shape

> **shape**: `T`

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
