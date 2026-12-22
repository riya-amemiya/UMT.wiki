[umt](../wiki/globals) / BinaryXorParser

# Type Alias: BinaryXorParser\<X, Y, A\>

> **BinaryXorParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `F2` *extends* `"1"` ? `BinaryXorParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryXorParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryXor.ts:7](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/types/logic/binaryXor.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
