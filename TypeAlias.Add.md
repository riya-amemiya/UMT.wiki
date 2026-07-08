[umt](../wiki/globals) / Add

# Type Alias: Add\<X, Y\>

> **Add**\<`X`, `Y`\> = `` `${X}` `` *extends* `` `-${infer N extends number}` `` ? `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${Add<N, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : [`Subtract`](../wiki/TypeAlias.Subtract)\<`Y`, `N`\> : `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? [`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `M`\> : [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<X>`, `...NumberToArray<Y>`\]\>

Defined in: [types/math/add.ts:7](https://github.com/riya-amemiya/UMT/blob/d2859020c364fb4c864914d645d0d7446bd96b48/package/main/src/types/math/add.ts#L7)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`
