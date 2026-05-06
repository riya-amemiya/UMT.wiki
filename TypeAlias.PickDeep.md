[umt](../wiki/globals) / PickDeep

# Type Alias: PickDeep\<T, K\>

> **PickDeep**\<`T`, `K`\> = [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`ProcessKeys`\<`T`, `K`\>\>

Defined in: [types/object/pickDeep.ts:35](https://github.com/riya-amemiya/UMT/blob/f875048f39b086215607c3cf149ad36bc632e004/package/main/src/types/object/pickDeep.ts#L35)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
