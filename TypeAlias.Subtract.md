[umt](../wiki/globals) / Subtract

# Type Alias: Subtract\<A, B\>

> **Subtract**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `Subtract`\<`M`, `N`\> : `` `-${Add<N, B>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? [`Length`](../wiki/TypeAlias.Length)\<\[`...NumberToArray<A>`, `...NumberToArray<M>`\]\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`A`\> *extends* \[`...NumberToArray<B>`, `...(infer R)`\] ? [`Length`](../wiki/TypeAlias.Length)\<`R`\> : [`NumberToArray`](../wiki/TypeAlias.NumberToArray)\<`B`\> *extends* \[`...NumberToArray<A>`, `...(infer R)`\] ? `` `-${Length<R>}` `` *extends* `` `${infer M extends number}` `` ? `M` : `never` : `never`

Defined in: [types/math/subtract.ts:7](https://github.com/riya-amemiya/UMT/blob/664fd7e69eae1ec418aa890264ad9672ca3a68e4/package/main/src/types/math/subtract.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
