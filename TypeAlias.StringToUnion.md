[umt](../wiki/globals) / StringToUnion

# Type Alias: StringToUnion\<S\>

> **StringToUnion**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `F` \| `StringToUnion`\<`R`\> : `never`

Defined in: [types/logic/stringToUnion.ts:2](https://github.com/riya-amemiya/UMT/blob/46c8cbbbce89666762fe25113b4c593f9b9dd3f1/package/main/src/types/logic/stringToUnion.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
