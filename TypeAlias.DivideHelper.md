[umt](../wiki/globals) / DivideHelper

# Type Alias: DivideHelper\<X, Y, A\>

> **DivideHelper**\<`X`, `Y`, `A`\> = [`BGreaterThanA`](../wiki/TypeAlias.BGreaterThanA)\<`X`, `Y`\> *extends* `true` ? `A` : `DivideHelper`\<[`Subtract`](../wiki/TypeAlias.Subtract)\<`X`, `Y`\>, `Y`, [`Add`](../wiki/TypeAlias.Add)\<`A`, `1`\>\>

Defined in: [types/math/divide.ts:24](https://github.com/riya-amemiya/UMT/blob/d2859020c364fb4c864914d645d0d7446bd96b48/package/main/src/types/math/divide.ts#L24)

## Type Parameters

### X

`X` *extends* `number`

### Y

`Y` *extends* `number`

### A

`A` *extends* `number` = `0`
