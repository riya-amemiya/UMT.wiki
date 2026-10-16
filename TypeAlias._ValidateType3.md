[umt](../wiki/globals) / \_ValidateType3

# Type Alias: \_ValidateType3\<T\>

> **\_ValidateType3**\<`T`\> = `T` *extends* `"bigint"` ? `bigint` : `T` *extends* `"any"` ? `any` : `T` *extends* `"unknown"` ? `unknown` : `T` *extends* `"never"` ? `never` : `T`

Defined in: [Validate/type.ts:87](https://github.com/riya-amemiya/UMT/blob/21e80b3080a2ed4c89a3ee49b78c408644a9f74e/package/main/src/Validate/type.ts#L87)

## Type Parameters

### T

`T`
