[umt](../wiki/globals) / UnknownReturnType

# Interface: UnknownReturnType

Defined in: [Validate/unknown/core.ts:13](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/unknown/core.ts#L13)

Return type produced by an `unknown` validator. Exposes the literal
`"unknown"` tag through the `type` field so `ValidateType<"unknown">` can
map it back to the `unknown` runtime type when consumed by downstream
helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/unknown/core.ts:15](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/unknown/core.ts#L15)

***

### type

> **type**: `"unknown"`

Defined in: [Validate/unknown/core.ts:16](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/unknown/core.ts#L16)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/unknown/core.ts:14](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/unknown/core.ts#L14)
