[umt](../wiki/globals) / Add

# Type Alias: Add\<X, Y\>

> **Add**\<`X`, `Y`\> = `` `${X}` `` *extends* `` `-${infer N extends number}` `` ? `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${Add<N, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : [`Subtract`](../wiki/TypeAlias.Subtract)\<`Y`, `N`\> : `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? [`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `M`\> : [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<X>`, `...NumberToArray<Y>`\]\>

Defined in: [types/math/add.ts:7](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/types/math/add.ts#L7)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`
