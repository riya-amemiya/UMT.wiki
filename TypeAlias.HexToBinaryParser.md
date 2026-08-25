[umt](../wiki/globals) / HexToBinaryParser

# Type Alias: HexToBinaryParser\<X, C\>

> **HexToBinaryParser**\<`X`, `C`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* `1` ? `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<X>>}` `` : `X` *extends* `` `${infer F}${infer R}` `` ? `HexToBinaryParser`\<`R`, `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<F>>}` ``\> : `C`

Defined in: [types/logic/hexToBinary.ts:5](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/types/logic/hexToBinary.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`
