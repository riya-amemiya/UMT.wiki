[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
