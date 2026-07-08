[umt](../wiki/globals) / BinaryFullAdderParser

# Type Alias: BinaryFullAdderParser\<X, Y, A, C\>

> **BinaryFullAdderParser**\<`X`, `Y`, `A`, `C`\> = `X` *extends* `` `${infer F}${infer R}` `` ? `Y` *extends* `` `${infer F2}${infer R2}` `` ? [`BinaryHalfAdderParser`](../wiki/TypeAlias.BinaryHalfAdderParser)\<`F`, `F2`\> *extends* `` `${infer F3}${infer R3}` `` ? [`BinaryHalfAdderParser`](../wiki/TypeAlias.BinaryHalfAdderParser)\<`R3`, `C`\> *extends* `` `${infer F4}${infer R4}` `` ? `BinaryFullAdderParser`\<`R`, `R2`, `` `${A}${R4}` ``, [`Binary1bitOrParser`](../wiki/TypeAlias.Binary1bitOrParser)\<`F3`, `F4`\>\> : `never` : `never` : `never` : `` `${A}${C}` ``

Defined in: [types/logic/binaryFullAdder.ts:29](https://github.com/riya-amemiya/UMT/blob/d2859020c364fb4c864914d645d0d7446bd96b48/package/main/src/types/logic/binaryFullAdder.ts#L29)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### A

`A` *extends* `string` = `""`

### C

`C` *extends* `string` = `"0"`
