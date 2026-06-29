[umt](../wiki/globals) / DivideHelper

# Type Alias: DivideHelper\<X, Y, A\>

> **DivideHelper**\<`X`, `Y`, `A`\> = [`BGreaterThanA`](../wiki/TypeAlias.BGreaterThanA)\<`X`, `Y`\> *extends* `true` ? `A` : `DivideHelper`\<[`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `Y`\>, `Y`, [`Add`](../wiki/TypeAlias.Add)\<`A`, `1`\>\>

Defined in: [types/math/divide.ts:24](https://github.com/riya-amemiya/UMT/blob/89779cd4141854a1041b0fbddf40b07eacb05a63/package/main/src/types/math/divide.ts#L24)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`

### A

`A` *extends* `number` = `0`
