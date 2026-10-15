[umt](../wiki/globals) / OneOfReturnType

# Interface: OneOfReturnType\<T\>

Defined in: [Validate/string/oneOf.ts:23](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/string/oneOf.ts#L23)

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

Defined in: [Validate/string/oneOf.ts:25](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/string/oneOf.ts#L25)

***

### type

> **type**: [`LiteralBrand`](../wiki/TypeAlias.LiteralBrand)\<`T`\>

Defined in: [Validate/string/oneOf.ts:26](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/string/oneOf.ts#L26)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/string/oneOf.ts:24](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/string/oneOf.ts#L24)
