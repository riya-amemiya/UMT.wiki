[umt](../wiki/globals) / Subtract

# Type Alias: Subtract\<A, B\>

> **Subtract**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `Subtract`\<`M`, `N`\> : `` `-${Add<N, B>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<A>`, `...NumberToArray<M>`\]\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`A`\> *extends* \[`...NumberToArray<B>`, `...(infer R)`\] ? [`Length`](../wiki/TypeAlias.Length)\<`R`\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`B`\> *extends* \[`...NumberToArray<A>`, `...(infer R)`\] ? `` `-${Length<R>}` `` *extends* `` `${infer M extends number}` `` ? `M` : `never` : `never`

Defined in: [types/math/subtract.ts:7](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/types/math/subtract.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
