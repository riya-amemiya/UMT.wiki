[umt](../wiki/globals) / StringToUnion

# Type Alias: StringToUnion\<S\>

> **StringToUnion**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `F` \| `StringToUnion`\<`R`\> : `never`

Defined in: [types/logic/stringToUnion.ts:2](https://github.com/riya-amemiya/UMT/blob/f875048f39b086215607c3cf149ad36bc632e004/package/main/src/types/logic/stringToUnion.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
