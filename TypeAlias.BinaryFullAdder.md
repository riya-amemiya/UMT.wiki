[umt](../wiki/globals) / BinaryFullAdder

# Type Alias: BinaryFullAdder\<X, Y, B\>

> **BinaryFullAdder**\<`X`, `Y`, `B`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`Y`\> ? [`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<[`ShiftString`](../wiki/TypeAlias.ShiftString)\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`BinaryFullAdderParser`](../wiki/TypeAlias.BinaryFullAdderParser)\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`X`, `B`\>\>, [`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`Y`, `B`\>\>\>\>\>, `B`\> : `never`

Defined in: [types/logic/binaryFullAdder.ts:9](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/types/logic/binaryFullAdder.ts#L9)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### B

`B` *extends* `number` = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\>
