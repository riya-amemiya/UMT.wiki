[umt](../wiki/globals) / AnyReturnType

# Interface: AnyReturnType

Defined in: [Validate/any/core.ts:18](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Validate/any/core.ts#L18)

Return type produced by an `any` validator. Exposes the literal `"any"`
tag through the `type` field so `ValidateType<"any">` can map it back to
the `any` runtime type when consumed by downstream helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/any/core.ts:20](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Validate/any/core.ts#L20)

***

### type

> **type**: `"any"`

Defined in: [Validate/any/core.ts:21](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Validate/any/core.ts#L21)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/any/core.ts:19](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Validate/any/core.ts#L19)
