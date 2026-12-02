[umt](../wiki/globals) / OneOfReturnType

# Interface: OneOfReturnType\<T\>

Defined in: [Validate/string/oneOf.ts:23](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/string/oneOf.ts#L23)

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

Defined in: [Validate/string/oneOf.ts:25](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/string/oneOf.ts#L25)

***

### type

> **type**: [`LiteralBrand`](../wiki/TypeAlias.LiteralBrand)\<`T`\>

Defined in: [Validate/string/oneOf.ts:26](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/string/oneOf.ts#L26)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/string/oneOf.ts:24](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Validate/string/oneOf.ts#L24)
