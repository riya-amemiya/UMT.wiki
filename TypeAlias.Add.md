[umt](../wiki/globals) / Add

# Type Alias: Add\<X, Y\>

> **Add**\<`X`, `Y`\> = `` `${X}` `` *extends* `` `-${infer N extends number}` `` ? `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${Add<N, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : [`Subtract`](../wiki/TypeAlias.Subtract)\<`Y`, `N`\> : `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? [`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `M`\> : [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<X>`, `...NumberToArray<Y>`\]\>

Defined in: [types/math/add.ts:7](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/types/math/add.ts#L7)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`
