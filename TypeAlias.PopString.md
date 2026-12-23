[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
