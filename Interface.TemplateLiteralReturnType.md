[umt](../wiki/globals) / TemplateLiteralReturnType

# Interface: TemplateLiteralReturnType\<T\>

Defined in: [Validate/templateLiteral/core.ts:61](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/templateLiteral/core.ts#L61)

Return type produced by a `templateLiteral` validator. Preserves the
literal template string type through the `type` field so consumers like
`union()`, `intersection()`, and `SchemaToInterface` can recover it.

## Type Parameters

### T

`T` *extends* `string`

The inferred template literal type

## Properties

### message

> **message**: `string`

Defined in: [Validate/templateLiteral/core.ts:63](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/templateLiteral/core.ts#L63)

***

### type

> **type**: `T`

Defined in: [Validate/templateLiteral/core.ts:64](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/templateLiteral/core.ts#L64)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/templateLiteral/core.ts:62](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/templateLiteral/core.ts#L62)
