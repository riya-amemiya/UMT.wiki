[umt](../wiki/globals) / BinaryFullAdder

# Type Alias: BinaryFullAdder\<X, Y, B\>

> **BinaryFullAdder**\<`X`, `Y`, `B`\> = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`Y`\> ? [`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<[`ShiftString`](../wiki/TypeAlias.ShiftString)\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`BinaryFullAdderParser`](../wiki/TypeAlias.BinaryFullAdderParser)\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`X`, `B`\>\>, [`StringReverse`](../wiki/TypeAlias.StringReverse)\<[`FirstNChars`](../wiki/TypeAlias.FirstNChars)\<`Y`, `B`\>\>\>\>\>, `B`\> : `never`

Defined in: [types/logic/binaryFullAdder.ts:9](https://github.com/riya-amemiya/UMT/blob/436cbc6122a6427bc8e1b76bc9821349f225a3b7/package/main/src/types/logic/binaryFullAdder.ts#L9)

## Type Parameters

### X

`X` *extends* `string`

### Y

`Y` *extends* `string`

### B

`B` *extends* `number` = [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\>
