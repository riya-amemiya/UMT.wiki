[umt](../wiki/globals) / BinaryNandParser

# Type Alias: BinaryNandParser\<X, Y, A\>

> **BinaryNandParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryNandParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `A` : `A`

Defined in: [types/logic/binaryNand.ts:7](https://github.com/riya-amemiya/UMT/blob/a1b5d46465ba67217538ca2c48727b011b0ef1d1/package/main/src/types/logic/binaryNand.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
