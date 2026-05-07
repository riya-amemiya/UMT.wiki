[umt](../wiki/globals) / NeverReturnType

# Interface: NeverReturnType

Defined in: [Validate/never/core.ts:13](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/never/core.ts#L13)

Return type produced by a `never` validator. Exposes the literal `"never"`
tag through the `type` field so `ValidateType<"never">` can map it back to
the `never` runtime type when consumed by downstream helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/never/core.ts:15](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/never/core.ts#L15)

***

### type

> **type**: `"never"`

Defined in: [Validate/never/core.ts:16](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/never/core.ts#L16)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/never/core.ts:14](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/never/core.ts#L14)
