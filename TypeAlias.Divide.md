[umt](../wiki/globals) / Divide

# Type Alias: Divide\<A, B\>

> **Divide**\<`A`, `B`\> = `A` *extends* `0` ? `never` : `B` *extends* `0` ? `never` : `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? [`DivideHelper`](../wiki/TypeAlias.DivideHelper)\<`N`, `M`\> : `` `-${DivideHelper<N, B>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${DivideHelper<A, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : [`DivideHelper`](../wiki/TypeAlias.DivideHelper)\<`A`, `B`\>

Defined in: [types/math/divide.ts:7](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/types/math/divide.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
