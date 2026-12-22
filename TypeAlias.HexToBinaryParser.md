[umt](../wiki/globals) / HexToBinaryParser

# Type Alias: HexToBinaryParser\<X, C\>

> **HexToBinaryParser**\<`X`, `C`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* `1` ? `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<X>>}` `` : `X` *extends* `` `${infer F}${infer R}` `` ? `HexToBinaryParser`\<`R`, `` `${C}${Decimal4bitTobinary<Hex4bitToDecimal<F>>}` ``\> : `C`

Defined in: [types/logic/hexToBinary.ts:5](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/types/logic/hexToBinary.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`
