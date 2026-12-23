[umt](../wiki/globals) / BinaryNandParser

# Type Alias: BinaryNandParser\<X, Y, A\>

> **BinaryNandParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryNandParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `A` : `A`

Defined in: [types/logic/binaryNand.ts:7](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/types/logic/binaryNand.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
