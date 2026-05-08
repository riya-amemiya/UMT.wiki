[umt](../wiki/globals) / BinaryAndParser

# Type Alias: BinaryAndParser\<X, Y, A\>

> **BinaryAndParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryAndParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryAndParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryAndParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryAnd.ts:7](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/types/logic/binaryAnd.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
