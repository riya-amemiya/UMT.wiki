[umt](../wiki/globals) / Chunk

# Type Alias: Chunk\<T, N, C, R\>

> **Chunk**\<`T`, `N`, `C`, `R`\> = `T` *extends* \[infer F, `...(infer L)`\] ? [`Length`](../wiki/TypeAlias.Length)\<`C`\> *extends* `N` ? `Chunk`\<`L`, `N`, \[`F`\], \[`...R`, `C`\]\> : `Chunk`\<`L`, `N`, \[`...C`, `F`\], `R`\> : [`Length`](../wiki/TypeAlias.Length)\<`C`\> *extends* `0` ? [`Length`](../wiki/TypeAlias.Length)\<`R`\> *extends* `0` ? `T`[] : `R` : \[`...R`, `C`\]

Defined in: [types/array/chunk.ts:3](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/types/array/chunk.ts#L3)

## Type Parameters

### T

`T`

### N

`N` *extends* `number`

### C

`C` *extends* `unknown`[] = \[\]

### R

`R` *extends* `unknown`[] = \[\]
