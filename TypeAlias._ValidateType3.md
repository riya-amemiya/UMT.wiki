[umt](../wiki/globals) / \_ValidateType3

# Type Alias: \_ValidateType3\<T\>

> **\_ValidateType3**\<`T`\> = `T` *extends* `"bigint"` ? `bigint` : `T` *extends* `"any"` ? `any` : `T` *extends* `"unknown"` ? `unknown` : `T` *extends* `"never"` ? `never` : `T`

Defined in: [Validate/type.ts:87](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Validate/type.ts#L87)

## Type Parameters

### T

`T`
