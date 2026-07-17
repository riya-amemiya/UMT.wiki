[umt](../wiki/globals) / ProcessKeys

# Type Alias: ProcessKeys\<T, K\>

> **ProcessKeys**\<`T`, `K`\> = `{ [I in keyof K]: K[I] extends string ? ConstructNestedObject<K[I], GetValueAtPath<T, K[I]>> : never }`\[`number`\]

Defined in: [types/object/pickDeep.ts:28](https://github.com/riya-amemiya/UMT/blob/d192f5e778066dfa5aab63eccc32f57b03c4d6c8/package/main/src/types/object/pickDeep.ts#L28)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
