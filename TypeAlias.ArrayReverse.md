[umt](../wiki/globals) / ArrayReverse

# Type Alias: ArrayReverse\<S, T\>

> **ArrayReverse**\<`S`, `T`\> = `S` *extends* \[infer F, `...(infer R)`\] ? `ArrayReverse`\<`R`, \[`F`, `...T`\]\> : `T`

Defined in: [types/logic/arrayReverse.ts:2](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/types/logic/arrayReverse.ts#L2)

## Type Parameters

### S

`S` *extends* `unknown`[]

### T

`T` *extends* `unknown`[] = \[\]
