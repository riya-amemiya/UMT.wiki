[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/c627a45427da8ad16be376734568dd60b1c502ca/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
