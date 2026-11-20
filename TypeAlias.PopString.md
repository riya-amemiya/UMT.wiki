[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
