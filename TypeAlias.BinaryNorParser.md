[umt](../wiki/globals) / BinaryNorParser

# Type Alias: BinaryNorParser\<X, Y, A\>

> **BinaryNorParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `BinaryNorParser`\<`R`, `R2`, `` `${A}0` ``\> : `F2` *extends* `"1"` ? `BinaryNorParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryNorParser`\<`R`, `R2`, `` `${A}1` ``\> : `A` : `A`

Defined in: [types/logic/binaryNor.ts:7](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/types/logic/binaryNor.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
