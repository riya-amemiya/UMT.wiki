[umt](../wiki/globals) / AnyReturnType

# Interface: AnyReturnType

Defined in: [Validate/any/core.ts:18](https://github.com/riya-amemiya/UMT/blob/f0f41ff87d0ed441f4c3e98a16943485e88d1d6e/package/main/src/Validate/any/core.ts#L18)

Return type produced by an `any` validator. Exposes the literal `"any"`
tag through the `type` field so `ValidateType<"any">` can map it back to
the `any` runtime type when consumed by downstream helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/any/core.ts:20](https://github.com/riya-amemiya/UMT/blob/f0f41ff87d0ed441f4c3e98a16943485e88d1d6e/package/main/src/Validate/any/core.ts#L20)

***

### type

> **type**: `"any"`

Defined in: [Validate/any/core.ts:21](https://github.com/riya-amemiya/UMT/blob/f0f41ff87d0ed441f4c3e98a16943485e88d1d6e/package/main/src/Validate/any/core.ts#L21)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/any/core.ts:19](https://github.com/riya-amemiya/UMT/blob/f0f41ff87d0ed441f4c3e98a16943485e88d1d6e/package/main/src/Validate/any/core.ts#L19)
