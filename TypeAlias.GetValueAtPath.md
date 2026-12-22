[umt](../wiki/globals) / GetValueAtPath

# Type Alias: GetValueAtPath\<T, P\>

> **GetValueAtPath**\<`T`, `P`\> = `P` *extends* `` `${infer Key}.${infer Rest}` `` ? `Key` *extends* keyof `T` ? `T`\[`Key`\] *extends* `object` ? `GetValueAtPath`\<`T`\[`Key`\], `Rest`\> : `never` : `never` : `P` *extends* keyof `T` ? `T`\[`P`\] : `never`

Defined in: [types/object/pickDeep.ts:6](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/types/object/pickDeep.ts#L6)

## Type Parameters

### T

`T`

### P

`P` *extends* `string`
