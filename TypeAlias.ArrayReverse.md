[umt](../wiki/globals) / ArrayReverse

# Type Alias: ArrayReverse\<S, T\>

> **ArrayReverse**\<`S`, `T`\> = `S` *extends* \[infer F, `...(infer R)`\] ? `ArrayReverse`\<`R`, \[`F`, `...T`\]\> : `T`

Defined in: [types/logic/arrayReverse.ts:2](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/types/logic/arrayReverse.ts#L2)

## Type Parameters

### S

`S` *extends* `unknown`[]

### T

`T` *extends* `unknown`[] = \[\]
