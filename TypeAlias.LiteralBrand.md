[umt](../wiki/globals) / LiteralBrand

# Type Alias: LiteralBrand\<T\>

> **LiteralBrand**\<`T`\> = `T` & `object`

Defined in: [Validate/type.ts:67](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Validate/type.ts#L67)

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
