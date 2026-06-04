[umt](../wiki/globals) / BigIntReturnType

# Interface: BigIntReturnType

Defined in: [Validate/bigint/core.ts:18](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/Validate/bigint/core.ts#L18)

Return type produced by a `bigint` validator. Structurally compatible with
`ValidateCoreReturnType<bigint>`, but exposes the literal `"bigint"` tag
through the `type` field so `ValidateType<"bigint">` can map it back to the
`bigint` runtime type when consumed by `object()`, `union()`, and friends.

## Properties

### message

> **message**: `string`

Defined in: [Validate/bigint/core.ts:20](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/Validate/bigint/core.ts#L20)

***

### type

> **type**: `"bigint"`

Defined in: [Validate/bigint/core.ts:21](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/Validate/bigint/core.ts#L21)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/bigint/core.ts:19](https://github.com/riya-amemiya/UMT/blob/6e8545507feda6c84bce7e6c04e7d5df8aef3974/package/main/src/Validate/bigint/core.ts#L19)
