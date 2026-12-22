[umt](../wiki/globals) / TemplateLiteralReturnType

# Interface: TemplateLiteralReturnType\<T\>

Defined in: [Validate/templateLiteral/core.ts:65](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Validate/templateLiteral/core.ts#L65)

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

Defined in: [Validate/templateLiteral/core.ts:67](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Validate/templateLiteral/core.ts#L67)

***

### type

> **type**: `T`

Defined in: [Validate/templateLiteral/core.ts:68](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Validate/templateLiteral/core.ts#L68)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/templateLiteral/core.ts:66](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Validate/templateLiteral/core.ts#L66)
