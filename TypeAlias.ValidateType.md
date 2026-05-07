[umt](../wiki/globals) / ValidateType

# Type Alias: ValidateType\<T\>

> **ValidateType**\<`T`\> = `T` *extends* `"string"` \| `"number"` \| `"boolean"` ? [`_ValidateType`](../wiki/TypeAlias._ValidateType)\<`T`\> : `T` *extends* `"undefined"` \| `"null"` ? [`_ValidateType2`](../wiki/TypeAlias._ValidateType2)\<`T`\> : `T` *extends* `"bigint"` \| `"any"` \| `"unknown"` \| `"never"` ? [`_ValidateType3`](../wiki/TypeAlias._ValidateType3)\<`T`\> : `T`

Defined in: [Validate/type.ts:90](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/type.ts#L90)

Maps string literal type names back to their TypeScript types

## Type Parameters

### T

`T`

The string literal type name ("string", "number", "boolean", "bigint", "undefined", "null", "any", "unknown", "never")

## Returns

The corresponding TypeScript type or the original type T when no tag matches
