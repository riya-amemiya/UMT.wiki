[umt](../wiki/globals) / ValidateType

# Type Alias: ValidateType\<T\>

> **ValidateType**\<`T`\> = `T` *extends* [`LiteralBrand`](../wiki/TypeAlias.LiteralBrand)\<infer L\> ? `L` : `T` *extends* `"string"` \| `"number"` \| `"boolean"` ? [`_ValidateType`](../wiki/TypeAlias._ValidateType)\<`T`\> : `T` *extends* `"undefined"` \| `"null"` ? [`_ValidateType2`](../wiki/TypeAlias._ValidateType2)\<`T`\> : `T` *extends* `"bigint"` \| `"any"` \| `"unknown"` \| `"never"` ? [`_ValidateType3`](../wiki/TypeAlias._ValidateType3)\<`T`\> : `T`

Defined in: [Validate/type.ts:103](https://github.com/riya-amemiya/UMT/blob/d192f5e778066dfa5aab63eccc32f57b03c4d6c8/package/main/src/Validate/type.ts#L103)

Maps string literal type names back to their TypeScript types

## Type Parameters

### T

`T`

The string literal type name ("string", "number", "boolean", "bigint", "undefined", "null", "any", "unknown", "never")

## Returns

The corresponding TypeScript type, the unwrapped literal when `T` is a `LiteralBrand`, or the original type `T` when no tag matches
