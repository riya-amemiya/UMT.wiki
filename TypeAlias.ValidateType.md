[umt](../wiki/globals) / ValidateType

# Type Alias: ValidateType\<T\>

> **ValidateType**\<`T`\> = `T` *extends* `"string"` \| `"number"` \| `"boolean"` ? [`_ValidateType`](../wiki/TypeAlias._ValidateType)\<`T`\> : `T` *extends* `"undefined"` \| `"null"` ? [`_ValidateType2`](../wiki/TypeAlias._ValidateType2)\<`T`\> : `T`

Defined in: [Validate/type.ts:73](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Validate/type.ts#L73)

Maps string literal type names back to their TypeScript types

## Type Parameters

### T

`T`

The string literal type name ("string", "number", "boolean")

## Returns

The corresponding TypeScript type (string, number, boolean) or the original type T
