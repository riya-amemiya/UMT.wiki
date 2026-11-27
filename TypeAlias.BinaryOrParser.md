[umt](../wiki/globals) / BinaryOrParser

# Type Alias: BinaryOrParser\<X, Y, A\>

> **BinaryOrParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `BinaryOrParser`\<`R`, `R2`, `` `${A}1` ``\> : `F2` *extends* `"1"` ? `BinaryOrParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryOrParser`\<`R`, `R2`, `` `${A}0` ``\> : `A` : `A`

Defined in: [types/logic/binaryOr.ts:7](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/types/logic/binaryOr.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
