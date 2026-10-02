[umt](../wiki/globals) / Types

# Type Alias: Types\<T\>

> **Types**\<`T`\> = `T` *extends* `string` \| `number` \| `boolean` ? [`_Types`](../wiki/TypeAlias._Types)\<`T`\> : `T` *extends* `undefined` \| `null` ? [`_Types2`](../wiki/TypeAlias._Types2)\<`T`\> : `T` *extends* `bigint` ? [`_Types3`](../wiki/TypeAlias._Types3)\<`T`\> : `T`

Defined in: [Validate/type.ts:24](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Validate/type.ts#L24)

Maps TypeScript types to their string literal representations

## Type Parameters

### T

`T`

The type to map

## Returns

"string" for string, "number" for number, "boolean" for boolean, "bigint" for bigint, or the original type T otherwise
