[umt](../wiki/globals) / AnyReturnType

# Interface: AnyReturnType

Defined in: [Validate/any/core.ts:13](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/any/core.ts#L13)

Return type produced by an `any` validator. Exposes the literal `"any"`
tag through the `type` field so `ValidateType<"any">` can map it back to
the `any` runtime type when consumed by downstream helpers.

## Properties

### message

> **message**: `string`

Defined in: [Validate/any/core.ts:15](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/any/core.ts#L15)

***

### type

> **type**: `"any"`

Defined in: [Validate/any/core.ts:16](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/any/core.ts#L16)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/any/core.ts:14](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/any/core.ts#L14)
