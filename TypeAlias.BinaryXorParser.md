[umt](../wiki/globals) / BinaryXorParser

# Type Alias: BinaryXorParser\<X, Y, A\>

> **BinaryXorParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryXor.ts:7](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/types/logic/binaryXor.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
