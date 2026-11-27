[umt](../wiki/globals) / ObjectValidator

# Type Alias: ObjectValidator\<T\>

> **ObjectValidator**\<`T`\> = ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<[`InferObject`](../wiki/TypeAlias.InferObject)\<`T`\>\>) & `object`

Defined in: [Validate/object/core.ts:58](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/Validate/object/core.ts#L58)

Object validator augmented with the original `shape` map. The shape map is
exposed so derived helpers such as `pick()`, `omit()`, `partial()`, and
`required()` can compose new object validators from existing ones.

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)

## Type Declaration

### shape

> **shape**: `T`
