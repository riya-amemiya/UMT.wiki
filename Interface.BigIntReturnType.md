[umt](../wiki/globals) / BigIntReturnType

# Interface: BigIntReturnType

Defined in: [Validate/bigint/core.ts:14](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/bigint/core.ts#L14)

Return type produced by a `bigint` validator. Structurally compatible with
`ValidateCoreReturnType<bigint>`, but exposes the literal `"bigint"` tag
through the `type` field so `ValidateType<"bigint">` can map it back to the
`bigint` runtime type when consumed by `object()`, `union()`, and friends.

## Properties

### message

> **message**: `string`

Defined in: [Validate/bigint/core.ts:16](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/bigint/core.ts#L16)

***

### type

> **type**: `"bigint"`

Defined in: [Validate/bigint/core.ts:17](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/bigint/core.ts#L17)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/bigint/core.ts:15](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/bigint/core.ts#L15)
