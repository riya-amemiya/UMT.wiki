[umt](../wiki/globals) / StringToUnion

# Type Alias: StringToUnion\<S\>

> **StringToUnion**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `F` \| `StringToUnion`\<`R`\> : `never`

Defined in: [types/logic/stringToUnion.ts:2](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/types/logic/stringToUnion.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
