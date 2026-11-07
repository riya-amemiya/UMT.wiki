[umt](../wiki/globals) / FirstNChars

# Type Alias: FirstNChars\<S, N, C, A\>

> **FirstNChars**\<`S`, `N`, `C`, `A`\> = `C`\[`"length"`\] *extends* `N` ? `A` : `S` *extends* `` `${infer Head}${infer Rest}` `` ? `FirstNChars`\<`Rest`, `N`, \[`...C`, `Head`\], `` `${A}${Head}` ``\> : `never`

Defined in: [types/logic/firstNChars.ts:1](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/types/logic/firstNChars.ts#L1)

## Type Parameters

### S

`S` *extends* `string`

### N

`N` *extends* `number`

### C

`C` *extends* `unknown`[] = \[\]

### A

`A` *extends* `string` = `""`
