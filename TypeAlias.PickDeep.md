[umt](../wiki/globals) / PickDeep

# Type Alias: PickDeep\<T, K\>

> **PickDeep**\<`T`, `K`\> = [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<[`ProcessKeys`](../wiki/TypeAlias.ProcessKeys)\<`T`, `K`\>\>

Defined in: [types/object/pickDeep.ts:38](https://github.com/riya-amemiya/UMT/blob/473422d59edfc52d652802a77db91637586873fe/package/main/src/types/object/pickDeep.ts#L38)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
