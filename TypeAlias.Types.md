[umt](../wiki/globals) / Types

# Type Alias: Types\<T\>

> **Types**\<`T`\> = `T` *extends* `string` \| `number` \| `boolean` ? [`_Types`](../wiki/TypeAlias._Types)\<`T`\> : `T` *extends* `undefined` \| `null` ? [`_Types2`](../wiki/TypeAlias._Types2)\<`T`\> : `T`

Defined in: [Validate/type.ts:21](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Validate/type.ts#L21)

Maps TypeScript types to their string literal representations

## Type Parameters

### T

`T`

The type to map

## Returns

"string" for string, "number" for number, "boolean" for boolean, or the original type T otherwise
