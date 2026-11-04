[umt](../wiki/globals) / BinaryXnorParser

# Type Alias: BinaryXnorParser\<X, Y, A\>

> **BinaryXnorParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryXnorParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryXnorParser`\<`R`, `R2`, `` `${A}0` ``\> : `F2` *extends* `"1"` ? `BinaryXnorParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryXnorParser`\<`R`, `R2`, `` `${A}1` ``\> : `A` : `A`

Defined in: [types/logic/binaryXnor.ts:7](https://github.com/riya-amemiya/UMT/blob/03e8174cda917a11c0b60e86426f3b6f68f71f23/package/main/src/types/logic/binaryXnor.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
