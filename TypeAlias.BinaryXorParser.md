[umt](../wiki/globals) / BinaryXorParser

# Type Alias: BinaryXorParser\<X, Y, A\>

> **BinaryXorParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryXor.ts:7](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/types/logic/binaryXor.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
