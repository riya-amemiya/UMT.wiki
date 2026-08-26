[umt](../wiki/globals) / FirstNChars

# Type Alias: FirstNChars\<S, N, C, A\>

> **FirstNChars**\<`S`, `N`, `C`, `A`\> = `C`\[`"length"`\] *extends* `N` ? `A` : `S` *extends* `` `${infer Head}${infer Rest}` `` ? `FirstNChars`\<`Rest`, `N`, \[`...C`, `Head`\], `` `${A}${Head}` ``\> : `never`

Defined in: [types/logic/firstNChars.ts:1](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/types/logic/firstNChars.ts#L1)

## Type Parameters

### S

`S` *extends* `string`

### N

`N` *extends* `number`

### C

`C` *extends* `unknown`[] = \[\]

### A

`A` *extends* `string` = `""`
