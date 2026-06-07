[umt](../wiki/globals) / BinaryHalfAdderParser

# Type Alias: BinaryHalfAdderParser\<X, Y, C\>

> **BinaryHalfAdderParser**\<`X`, `Y`, `C`\> = `C` *extends* `""` ? `BinaryHalfAdderParser`\<`X`, `Y`, [`Binary1bitAndParser`](../wiki/TypeAlias.Binary1bitAndParser)\<`X`, `Y`\>\> : `` `${C}${Binary1bitXorParser<X, Y>}` ``

Defined in: [types/logic/binaryHalfAdder.ts:10](https://github.com/riya-amemiya/UMT/blob/b4ab0d697754c9823152a1bf451fce7446120afa/package/main/src/types/logic/binaryHalfAdder.ts#L10)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### C

`C` *extends* `string` = `""`
