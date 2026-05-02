[umt](../wiki/globals) / Add

# Type Alias: Add\<X, Y\>

> **Add**\<`X`, `Y`\> = `` `${X}` `` *extends* `` `-${infer N extends number}` `` ? `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${Add<N, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : [`Subtract`](../wiki/TypeAlias.Subtract)\<`Y`, `N`\> : `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? [`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `M`\> : [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<X>`, `...NumberToArray<Y>`\]\>

Defined in: [types/math/add.ts:7](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/types/math/add.ts#L7)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`
