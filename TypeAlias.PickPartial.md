[umt](../wiki/globals) / PickPartial

# Type Alias: PickPartial\<T, K\>

> **PickPartial**\<`T`, `K`\> = `Omit`\<`T`, `K`\> & `Partial`\<`Pick`\<`T`, `K`\>\>

Defined in: [types/object/pickPartial.ts:6](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/types/object/pickPartial.ts#L6)

Makes specified keys optional in an object type

## Type Parameters

### T

`T`

The object type

### K

`K` *extends* keyof `T`

The keys to make optional
