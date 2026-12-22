[umt](../wiki/globals) / ObjectValidator

# Type Alias: ObjectValidator\<T\>

> **ObjectValidator**\<`T`\> = ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>) & `object`

Defined in: [Validate/object/core.ts:58](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Validate/object/core.ts#L58)

Object validator augmented with the original `shape` map. The shape map is
exposed so derived helpers such as `pick()`, `omit()`, `partial()`, and
`required()` can compose new object validators from existing ones.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)

## Type Declaration

### shape

> **shape**: `T`
