[umt](../wiki/globals) / BinaryFullAdder

# Type Alias: BinaryFullAdder\<X, Y, B\>

> **BinaryFullAdder**\<`X`, `Y`, `B`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`Y`\> ? [`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<[`ShiftString`](../wiki/TypeAlias.ShiftString)\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<`BinaryFullAdderParser`\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`X`, `B`\>\>, [`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`Y`, `B`\>\>\>\>\>, `B`\> : `never`

Defined in: [types/logic/binaryFullAdder.ts:9](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/types/logic/binaryFullAdder.ts#L9)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### B

`B` *extends* `number` = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\>
