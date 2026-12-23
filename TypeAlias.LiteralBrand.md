[umt](../wiki/globals) / LiteralBrand

# Type Alias: LiteralBrand\<T\>

> **LiteralBrand**\<`T`\> = `T` & `object`

Defined in: [Validate/type.ts:67](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Validate/type.ts#L67)

Branded literal type used by validators (such as `oneOf`) that need to keep
a string literal verbatim through `ValidateType`. The brand prevents the
literal from colliding with reserved type tags like `"string"`, `"number"`,
or `"boolean"` when the same string also happens to name a primitive type.

## Type Parameters

### T

`T` *extends* `string`

The literal value preserved by the brand

## Type Declaration

### \[LITERAL\_BRAND\]

> `readonly` **\[LITERAL\_BRAND\]**: `T`
