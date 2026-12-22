[umt](../wiki/globals) / OneOfReturnType

# Interface: OneOfReturnType\<T\>

Defined in: [Validate/string/oneOf.ts:23](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Validate/string/oneOf.ts#L23)

Return type produced by a `oneOf` validator. Structurally compatible with
`ValidateCoreReturnType<unknown>`, but exposes the literal union via a
`LiteralBrand` so the inferred type can flow through `object()`, `union()`,
and `intersection()` without being collapsed by `ValidateType`.

## Type Parameters

### T

`T` *extends* `string`

## Properties

### message

> **message**: `string`

Defined in: [Validate/string/oneOf.ts:25](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Validate/string/oneOf.ts#L25)

***

### type

> **type**: [`LiteralBrand`](../wiki/TypeAlias.LiteralBrand)\<`T`\>

Defined in: [Validate/string/oneOf.ts:26](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Validate/string/oneOf.ts#L26)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/string/oneOf.ts:24](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Validate/string/oneOf.ts#L24)
