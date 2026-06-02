[umt](../wiki/globals) / ArrayReverse

# Type Alias: ArrayReverse\<S, T\>

> **ArrayReverse**\<`S`, `T`\> = `S` *extends* \[infer F, `...(infer R)`\] ? `ArrayReverse`\<`R`, \[`F`, `...T`\]\> : `T`

Defined in: [types/logic/arrayReverse.ts:2](https://github.com/riya-amemiya/UMT/blob/684ca88f8d24e169f1e360c24a3c3e9734b6d88f/package/main/src/types/logic/arrayReverse.ts#L2)

## Type Parameters

### S

`S` *extends* `unknown`[]

### T

`T` *extends* `unknown`[] = \[\]
