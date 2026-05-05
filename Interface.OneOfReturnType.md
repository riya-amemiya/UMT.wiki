[umt](../wiki/globals) / OneOfReturnType

# Interface: OneOfReturnType\<T\>

Defined in: [Validate/string/oneOf.ts:19](https://github.com/riya-amemiya/UMT/blob/166b16f620eb6daaee2109145048a784793c3b7b/package/main/src/Validate/string/oneOf.ts#L19)

Return type produced by a `oneOf` validator. Structurally compatible with
`ValidateCoreReturnType<unknown>`, but exposes the literal union directly
via the `type` field so the inferred type can flow through `object()`,
`union()`, and `intersection()` without being collapsed to `string`.

## Type Parameters

### T

`T` *extends* `string`

## Properties

### message

> **message**: `string`

Defined in: [Validate/string/oneOf.ts:21](https://github.com/riya-amemiya/UMT/blob/166b16f620eb6daaee2109145048a784793c3b7b/package/main/src/Validate/string/oneOf.ts#L21)

***

### type

> **type**: `T`

Defined in: [Validate/string/oneOf.ts:22](https://github.com/riya-amemiya/UMT/blob/166b16f620eb6daaee2109145048a784793c3b7b/package/main/src/Validate/string/oneOf.ts#L22)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/string/oneOf.ts:20](https://github.com/riya-amemiya/UMT/blob/166b16f620eb6daaee2109145048a784793c3b7b/package/main/src/Validate/string/oneOf.ts#L20)
