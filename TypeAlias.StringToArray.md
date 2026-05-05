[umt](../wiki/globals) / StringToArray

# Type Alias: StringToArray\<S, T\>

> **StringToArray**\<`S`, `T`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `StringToArray`\<`R`, \[`...T`, `F`\]\> : `T`

Defined in: [types/logic/stringToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/types/logic/stringToArray.ts#L2)

## Type Parameters

### S

`S` *extends* `string`

### T

`T` *extends* `unknown`[] = \[\]
