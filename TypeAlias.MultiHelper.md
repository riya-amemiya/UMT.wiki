[umt](../wiki/globals) / MultiHelper

# Type Alias: MultiHelper\<X, Y, A\>

> **MultiHelper**\<`X`, `Y`, `A`\> = `` `${X}` `` *extends* `` `-${infer N extends number}` `` ? `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `MultiHelper`\<`N`, `M`, `A`\> : `` `-${MultiHelper<N, Y, A>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `` `${Y}` `` *extends* `` `-${infer M extends number}` `` ? `` `-${MultiHelper<X, M, A>}` `` *extends* `` `${infer R extends number}` `` ? `R` : `never` : `Y` *extends* `0` ? `A` : `MultiHelper`\<`X`, [`Subtract`](../wiki/TypeAlias.Subtract)\<`Y`, `1`\>, [`Add`](../wiki/TypeAlias.Add)\<`X`, `A`\>\>

Defined in: [types/math/multiply.ts:8](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/types/math/multiply.ts#L8)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`

### A

`A` *extends* `number` = `0`
