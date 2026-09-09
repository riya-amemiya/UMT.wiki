[umt](../wiki/globals) / PickPartial

# Type Alias: PickPartial\<T, K\>

> **PickPartial**\<`T`, `K`\> = `Omit`\<`T`, `K`\> & `Partial`\<`Pick`\<`T`, `K`\>\>

Defined in: [types/object/pickPartial.ts:6](https://github.com/riya-amemiya/UMT/blob/257848bed72bfadd5689f16af6d20c7fa3cac148/package/main/src/types/object/pickPartial.ts#L6)

Makes specified keys optional in an object type

## Type Parameters

### T

`T`

The object type

### K

`K` *extends* keyof `T`

The keys to make optional
