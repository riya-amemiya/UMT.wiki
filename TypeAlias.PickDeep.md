[umt](../wiki/globals) / PickDeep

# Type Alias: PickDeep\<T, K\>

> **PickDeep**\<`T`, `K`\> = [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<[`ProcessKeys`](../wiki/TypeAlias.ProcessKeys)\<`T`, `K`\>\>

Defined in: [types/object/pickDeep.ts:38](https://github.com/riya-amemiya/UMT/blob/ddab613991f324f56275fecf311d8ff553874355/package/main/src/types/object/pickDeep.ts#L38)

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]
