[umt](../wiki/globals) / TemplateLiteralReturnType

# Interface: TemplateLiteralReturnType\<T\>

Defined in: [Validate/templateLiteral/core.ts:59](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/templateLiteral/core.ts#L59)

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

Defined in: [Validate/templateLiteral/core.ts:61](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/templateLiteral/core.ts#L61)

***

### type

> **type**: `T`

Defined in: [Validate/templateLiteral/core.ts:62](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/templateLiteral/core.ts#L62)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/templateLiteral/core.ts:60](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/templateLiteral/core.ts#L60)
