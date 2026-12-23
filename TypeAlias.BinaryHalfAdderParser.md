[umt](../wiki/globals) / BinaryHalfAdderParser

# Type Alias: BinaryHalfAdderParser\<X, Y, C\>

> **BinaryHalfAdderParser**\<`X`, `Y`, `C`\> = `C` *extends* `""` ? `BinaryHalfAdderParser`\<`X`, `Y`, [`Binary1bitAndParser`](../wiki/TypeAlias.Binary1bitAndParser)\<`X`, `Y`\>\> : `` `${C}${Binary1bitXorParser<X, Y>}` ``

Defined in: [types/logic/binaryHalfAdder.ts:10](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/types/logic/binaryHalfAdder.ts#L10)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### C

`C` *extends* `string` = `""`
