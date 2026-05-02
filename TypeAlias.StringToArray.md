[umt](../wiki/globals) / StringToArray

# Type Alias: StringToArray\<S, T\>

> **StringToArray**\<`S`, `T`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `StringToArray`\<`R`, \[`...T`, `F`\]\> : `T`

Defined in: [types/logic/stringToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/types/logic/stringToArray.ts#L2)

## Type Parameters

### S

`S` *extends* `string`

### T

`T` *extends* `unknown`[] = \[\]
