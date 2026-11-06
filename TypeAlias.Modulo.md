[umt](../wiki/globals) / Modulo

# Type Alias: Modulo\<A, B\>

> **Modulo**\<`A`, `B`\> = `` `${A}` `` *extends* `` `-${infer N extends number}` `` ? `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `Modulo`\<`N`, `M`\> : `Modulo`\<`N`, `B`\> : `` `${B}` `` *extends* `` `-${infer M extends number}` `` ? `Modulo`\<`A`, `M`\> : [`BGreaterThanA`](../wiki/TypeAlias.BGreaterThanA)\<`A`, `B`\> *extends* `true` ? `A` : `Modulo`\<[`Subtract`](../wiki/TypeAlias.Subtract)\<`A`, `B`\>, `B`\>

Defined in: [types/math/modulo.ts:6](https://github.com/riya-amemiya/UMT/blob/5afc6511c19902b6a956f2e3cc35b6ed39e5edd4/package/main/src/types/math/modulo.ts#L6)

## Type Parameters

### A

`A` *extends* `number`

### B

`B` *extends* `number`
