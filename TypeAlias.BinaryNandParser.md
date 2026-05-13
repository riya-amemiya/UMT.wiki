[umt](../wiki/globals) / BinaryNandParser

# Type Alias: BinaryNandParser\<X, Y, A\>

> **BinaryNandParser**\<`X`, `Y`, `A`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? `F` *extends* `"1"` ? `F2` *extends* `"1"` ? `BinaryNandParser`\<`R`, `R2`, `` `${A}0` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `BinaryNandParser`\<`R`, `R2`, `` `${A}1` ``\> : `A` : `A`

Defined in: [types/logic/binaryNand.ts:7](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/types/logic/binaryNand.ts#L7)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`
