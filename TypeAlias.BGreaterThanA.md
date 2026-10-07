[umt](../wiki/globals) / BGreaterThanA

# Type Alias: BGreaterThanA\<A, B\>

> **BGreaterThanA**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `BGreaterThanA`\<`N`, `M`\> : `BGreaterThanA`\<`N`, `B`\> : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `BGreaterThanA`\<`A`, `M`\> : [`ZeroAorB`](../wiki/TypeAlias.ZeroAorB)\<`A`, `B`\> *extends* `true` ? [`Equal`](../wiki/TypeAlias.Equal)\<`A`, `B`\> *extends* `true` ? `false` : `A` *extends* `0` ? `true` : `false` : `BGreaterThanA`\<[`Subtract`](../wiki/TypeAlias.Subtract)\<`A`, `1`\>, [`Subtract`](../wiki/TypeAlias.Subtract)\<`B`, `1`\>\>

Defined in: [types/logic/bGreaterThanA.ts:7](https://github.com/riya-amemiya/UMT/blob/7d8a0b8a8497d17798bc6b89dfb84b172d14cb61/package/main/src/types/logic/bGreaterThanA.ts#L7)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
