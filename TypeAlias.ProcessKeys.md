[umt](../wiki/globals) / ProcessKeys

# Type Alias: ProcessKeys\<T, K\>

> **ProcessKeys**\<`T`, `K`\> = `{ [I in keyof K]: K[I] extends string ? ConstructNestedObject<K[I], GetValueAtPath<T, K[I]>> : never }`\[`number`\]

Defined in: [types/object/pickDeep.ts:28](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/types/object/pickDeep.ts#L28)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
