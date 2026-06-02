[umt](../wiki/globals) / HexToBinaryParser

# Type Alias: HexToBinaryParser\<X, C\>

> **HexToBinaryParser**\<`X`, `C`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* `1` ? `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<X>>}` `` : `X` *extends* `` `${infer F}${infer R}` `` ? `HexToBinaryParser`\<`R`, `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<F>>}` ``\> : `C`

Defined in: [types/logic/hexToBinary.ts:5](https://github.com/riya-amemiya/UMT/blob/ea0876a68c4117e777efcd16c7c979a34b2a8e30/package/main/src/types/logic/hexToBinary.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`
