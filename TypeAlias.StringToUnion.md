[umt](../wiki/globals) / StringToUnion

# Type Alias: StringToUnion\<S\>

> **StringToUnion**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `F` \| `StringToUnion`\<`R`\> : `never`

Defined in: [types/logic/stringToUnion.ts:2](https://github.com/riya-amemiya/UMT/blob/406aa70b51fb9777039098549811fba77d302aed/package/main/src/types/logic/stringToUnion.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
