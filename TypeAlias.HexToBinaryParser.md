[umt](../wiki/globals) / HexToBinaryParser

# Type Alias: HexToBinaryParser\<X, C\>

> **HexToBinaryParser**\<`X`, `C`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* `1` ? `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<X>>}` `` : `X` *extends* `` `${infer F}${infer R}` `` ? `HexToBinaryParser`\<`R`, `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<F>>}` ``\> : `C`

Defined in: [types/logic/hexToBinary.ts:5](https://github.com/riya-amemiya/UMT/blob/7d8e5411dad49f806c3a3775ad8a230c335838b1/package/main/src/types/logic/hexToBinary.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`
