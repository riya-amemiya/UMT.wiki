[umt](../wiki/globals) / ProcessKeys

# Type Alias: ProcessKeys\<T, K\>

> **ProcessKeys**\<`T`, `K`\> = `{ [I in keyof K]: K[I] extends string ? ConstructNestedObject<K[I], GetValueAtPath<T, K[I]>> : never }`\[`number`\]

Defined in: [types/object/pickDeep.ts:28](https://github.com/riya-amemiya/UMT/blob/bd76b643d2ba83e23b351aaffc553880cf1ac464/package/main/src/types/object/pickDeep.ts#L28)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
