[umt](../wiki/globals) / LiteralBrand

# Type Alias: LiteralBrand\<T\>

> **LiteralBrand**\<`T`\> = `T` & `object`

Defined in: [Validate/type.ts:67](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/Validate/type.ts#L67)

Branded literal type used by validators (such as `oneOf`) that need to keep
a string literal verbatim through `ValidateType`. The brand prevents the
literal from colliding with reserved type tags like `"string"`, `"number"`,
or `"boolean"` when the same string also happens to name a primitive type.

## Type Declaration

### \[LITERAL\_BRAND\]

> `readonly` **\[LITERAL\_BRAND\]**: `T`

## Type Parameters

### T

`T` *extends* `string`

The literal value preserved by the brand
