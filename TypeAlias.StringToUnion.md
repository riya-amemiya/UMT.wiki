[umt](../wiki/globals) / StringToUnion

# Type Alias: StringToUnion\<S\>

> **StringToUnion**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `F` \| `StringToUnion`\<`R`\> : `never`

Defined in: [types/logic/stringToUnion.ts:2](https://github.com/riya-amemiya/UMT/blob/d3180b871582b5101123c10fcfe42c62322ffdc5/package/main/src/types/logic/stringToUnion.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
