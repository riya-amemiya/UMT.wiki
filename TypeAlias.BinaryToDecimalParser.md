[umt](../wiki/globals) / BinaryToDecimalParser

# Type Alias: BinaryToDecimalParser\<X, C, A, FL\>

> **BinaryToDecimalParser**\<`X`, `C`, `A`, `FL`\> = `X` *extends* `` `${infer F}${infer R}` `` ? [`LengthOfString`](../wiki/TypeAlias.LengthOfString)\<`X`\> *extends* `8` ? `F` *extends* `"1"` ? `` `-${BinaryToDecimalParser<StringReverse<R>, C, A, true>}` `` : `BinaryToDecimalParser`\<[`StringReverse`](../wiki/TypeAlias.StringReverse)\<`R`\>, `C`, `A`, `FL`\> : `FL` *extends* `false` ? `F` *extends* `"1"` ? `BinaryToDecimalParser`\<`R`, \[`...C`, `...C`\], \[`...A`, `...C`\], `FL`\> : `BinaryToDecimalParser`\<`R`, \[`...C`, `...C`\], `A`, `FL`\> : `F` *extends* `"1"` ? `BinaryToDecimalParser`\<`R`, \[`...C`, `...C`\], `A`, `FL`\> : `BinaryToDecimalParser`\<`R`, \[`...C`, `...C`\], \[`...A`, `...C`\], `FL`\> : `FL` *extends* `true` ? [`Length`](../wiki/TypeAlias.Length)\<`A`\> : [`Length`](../wiki/TypeAlias.Length)\<[`Shift`](../wiki/TypeAlias.Shift)\<`A`\>\>

Defined in: [types/logic/binaryToDecimal.ts:6](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/types/logic/binaryToDecimal.ts#L6)

## Type Parameters

### X

`X` *extends* `string`

### C

`C` *extends* `unknown`[] = \[`""`\]

### A

`A` *extends* `unknown`[] = \[`""`\]

### FL

`FL` *extends* `boolean` = `false`
