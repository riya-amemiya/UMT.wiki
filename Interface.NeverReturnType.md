[umt](../wiki/globals) / NeverReturnType

# Interface: NeverReturnType

Defined in: [Validate/never/core.ts:18](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/Validate/never/core.ts#L18)

Return type produced by a `never` validator. Exposes the literal `"never"`
tag through the `type` field so `ValidateType<"never">` can map it back to
the `never` runtime type when consumed by downstream helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/never/core.ts:20](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/Validate/never/core.ts#L20)

***

### type

> **type**: `"never"`

Defined in: [Validate/never/core.ts:21](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/Validate/never/core.ts#L21)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/never/core.ts:19](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/Validate/never/core.ts#L19)
