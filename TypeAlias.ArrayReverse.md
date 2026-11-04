[umt](../wiki/globals) / ArrayReverse

# Type Alias: ArrayReverse\<S, T\>

> **ArrayReverse**\<`S`, `T`\> = `S` *extends* \[infer F, `...(infer R)`\] ? `ArrayReverse`\<`R`, \[`F`, `...T`\]\> : `T`

Defined in: [types/logic/arrayReverse.ts:2](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/types/logic/arrayReverse.ts#L2)

## Type Parameters

### S

`S` *extends* `unknown`[]

### T

`T` *extends* `unknown`[] = \[\]
