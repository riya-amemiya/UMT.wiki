[umt](../wiki/globals) / Divide

# Type Alias: Divide\<A, B\>

> **Divide**\<`A`, `B`\> = `A` *extends* `0` ? `never` : `B` *extends* `0` ? `never` : `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `DivideHelper`\<`N`, `M`\> : `` `-${DivideHelper<N, B>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${DivideHelper<A, M>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `DivideHelper`\<`A`, `B`\>

Defined in: [types/math/divide.ts:7](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/types/math/divide.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
