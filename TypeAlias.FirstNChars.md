[umt](../wiki/globals) / FirstNChars

# Type Alias: FirstNChars\<S, N, C, A\>

> **FirstNChars**\<`S`, `N`, `C`, `A`\> = `C`\[`"length"`\] *extends* `N` ? `A` : `S` *extends* `` `${infer Head}${infer Rest}` `` ? `FirstNChars`\<`Rest`, `N`, \[`...C`, `Head`\], `` `${A}${Head}` ``\> : `never`

Defined in: [types/logic/firstNChars.ts:1](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/types/logic/firstNChars.ts#L1)

## Type Parameters

### S

`S` *extends* `string`

### N

`N` *extends* `number`

### C

`C` *extends* `unknown`[] = \[\]

### A

`A` *extends* `string` = `""`
