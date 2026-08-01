[umt](../wiki/globals) / BinaryToHexParser

# Type Alias: BinaryToHexParser\<X, C, A\>

> **BinaryToHexParser**\<`X`, `C`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`` `${F}${C}` ``\> *extends* `4` ? `BinaryToHexParser`\<`R`, `""`, `` `${A}${Decimal4bitToHex<`${BinaryToDecimalParser<`${F}${C}`>}`>}` ``\> : `BinaryToHexParser`\<`R`, `` `${F}${C}` ``, `A`\> : `A`

Defined in: [types/logic/binaryToHex.ts:5](https://github.com/riya-amemiya/UMT/blob/d3c359ad4882fe28fbfd77dd023794bb7a3f90bf/package/main/src/types/logic/binaryToHex.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`

### A

`A` *extends* `string` = `""`
