[umt](../wiki/globals) / StringToArray

# Type Alias: StringToArray\<S, T\>

> **StringToArray**\<`S`, `T`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `StringToArray`\<`R`, \[`...T`, `F`\]\> : `T`

Defined in: [types/logic/stringToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/3de0ccafd073619618fe6c856f898d4663886442/package/main/src/types/logic/stringToArray.ts#L2)

## Type Parameters

### S

`S` *extends* `string`

### T

`T` *extends* `unknown`[] = \[\]
