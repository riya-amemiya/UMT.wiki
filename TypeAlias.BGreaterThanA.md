[umt](../wiki/globals) / BGreaterThanA

# Type Alias: BGreaterThanA\<A, B\>

> **BGreaterThanA**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `BGreaterThanA`\<`N`, `M`\> : `BGreaterThanA`\<`N`, `B`\> : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `BGreaterThanA`\<`A`, `M`\> : [`ZeroAorB`](../wiki/TypeAlias.ZeroAorB)\<`A`, `B`\> *extends* `true` ? [`Equal`](../wiki/TypeAlias.Equal)\<`A`, `B`\> *extends* `true` ? `false` : `A` *extends* `0` ? `true` : `false` : `BGreaterThanA`\<[`Subtract`](../wiki/TypeAlias.Subtract)\<`A`, `1`\>, [`Subtract`](../wiki/TypeAlias.Subtract)\<`B`, `1`\>\>

Defined in: [types/logic/bGreaterThanA.ts:7](https://github.com/riya-amemiya/UMT/blob/a733931a5b4b6346dbf7f0d688ee4d1d8a254bcf/package/main/src/types/logic/bGreaterThanA.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
