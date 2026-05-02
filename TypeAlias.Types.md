[umt](../wiki/globals) / Types

# Type Alias: Types\<T\>

> **Types**\<`T`\> = `T` *extends* `string` \| `number` \| `boolean` ? [`_Types`](../wiki/TypeAlias._Types)\<`T`\> : `T` *extends* `undefined` \| `null` ? [`_Types2`](../wiki/TypeAlias._Types2)\<`T`\> : `T`

Defined in: [Validate/type.ts:21](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/Validate/type.ts#L21)

Maps TypeScript types to their string literal representations

## Type Parameters

### T

`T`

The type to map

## Returns

"string" for string, "number" for number, "boolean" for boolean, or the original type T otherwise
