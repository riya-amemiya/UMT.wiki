[umt](../wiki/globals) / BinaryToHexParser

# Type Alias: BinaryToHexParser\<X, C, A\>

> **BinaryToHexParser**\<`X`, `C`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`` `${F}${C}` ``\> *extends* `4` ? `BinaryToHexParser`\<`R`, `""`, `` `${A}${Decimal4bitToHex<`${BinaryToDecimalParser<`${F}${C}`>}`>}` ``\> : `BinaryToHexParser`\<`R`, `` `${F}${C}` ``, `A`\> : `A`

Defined in: [types/logic/binaryToHex.ts:5](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/types/logic/binaryToHex.ts#L5)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `string` = `""`

### A

`A` *extends* `string` = `""`
