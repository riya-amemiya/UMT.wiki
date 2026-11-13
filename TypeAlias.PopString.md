[umt](../wiki/globals) / PopString

# Type Alias: PopString\<S\>

> **PopString**\<`S`\> = `S` *extends* `` `${infer F}${infer R}` `` ? `R` *extends* `""` ? `""` : `` `${F}${PopString<R>}` `` : `never`

Defined in: [types/logic/popString.ts:2](https://github.com/riya-amemiya/UMT/blob/17098e0ec7a062b060135007e50ff5f21898f100/package/main/src/types/logic/popString.ts#L2)

## Type Parameters

### S

`S` *extends* `string`
