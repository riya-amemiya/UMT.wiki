[umt](../wiki/globals) / StringToArray

# Type Alias: StringToArray\<S, T\>

> **StringToArray**\<`S`, `T`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `StringToArray`\<`R`, \[`...T`, `F`\]\> : `T`

Defined in: [types/logic/stringToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/types/logic/stringToArray.ts#L2)

## Type Parameters

### S

`S` *extends* `string`

### T

`T` *extends* `unknown`[] = \[\]
