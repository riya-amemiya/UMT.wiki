[umt](../wiki/globals) / Subtract

# Type Alias: Subtract\<A, B\>

> **Subtract**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `Subtract`\<`M`, `N`\> : `` `-${Add<N, B>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<A>`, `...NumberToArray<M>`\]\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`A`\> *extends* \[`...NumberToArray<B>`, `...(infer R)`\] ? [`Length`](../wiki/TypeAlias.Length)\<`R`\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`B`\> *extends* \[`...NumberToArray<A>`, `...(infer R)`\] ? `` `-${Length<R>}` `` *extends* `` `${infer M extends number}` `` ? `M` : `never` : `never`

Defined in: [types/math/subtract.ts:7](https://github.com/riya-amemiya/UMT/blob/9099e73f1cbc5814e4c796613bb343c5380fddc2/package/main/src/types/math/subtract.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
