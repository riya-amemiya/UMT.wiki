[umt](../wiki/globals) / PickDeep

# Type Alias: PickDeep\<T, K\>

> **PickDeep**\<`T`, `K`\> = [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`ProcessKeys`\<`T`, `K`\>\>

Defined in: [types/object/pickDeep.ts:35](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/types/object/pickDeep.ts#L35)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
