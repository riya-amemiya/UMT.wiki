[umt](../wiki/globals) / PickDeep

# Type Alias: PickDeep\<T, K\>

> **PickDeep**\<`T`, `K`\> = [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<[`ProcessKeys`](../wiki/TypeAlias.ProcessKeys)\<`T`, `K`\>\>

Defined in: [types/object/pickDeep.ts:38](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/types/object/pickDeep.ts#L38)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
