[umt](../wiki/globals) / BinaryAndParser

# Type Alias: BinaryAndParser\<X, Y, A\>

> **BinaryAndParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryAndParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryAndParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryAndParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryAnd.ts:7](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/types/logic/binaryAnd.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
