[umt](../wiki/globals) / UnknownReturnType

# Interface: UnknownReturnType

Defined in: [Validate/unknown/core.ts:18](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Validate/unknown/core.ts#L18)

Return type produced by an `unknown` validator. Exposes the literal
`"unknown"` tag through the `type` field so `ValidateType<"unknown">` can
map it back to the `unknown` runtime type when consumed by downstream
helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/unknown/core.ts:20](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Validate/unknown/core.ts#L20)

***

### type

> **type**: `"unknown"`

Defined in: [Validate/unknown/core.ts:21](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Validate/unknown/core.ts#L21)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/unknown/core.ts:19](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Validate/unknown/core.ts#L19)
