[umt](../wiki/globals) / StringToArray

# Type Alias: StringToArray\<S, T\>

> **StringToArray**\<`S`, `T`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `StringToArray`\<`R`, \[`...T`, `F`\]\> : `T`

Defined in: [types/logic/stringToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/664fd7e69eae1ec418aa890264ad9672ca3a68e4/package/main/src/types/logic/stringToArray.ts#L2)

## Type Parameters

### S

`S` *extends* `string`

### T

`T` *extends* `unknown`[] = \[\]
