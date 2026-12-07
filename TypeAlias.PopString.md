[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
