[umt](../wiki/globals) / \_ValidateType3

# Type Alias: \_ValidateType3\<T\>

> **\_ValidateType3**\<`T`\> = `T` *extends* `"bigint"` ? `bigint` : `T` *extends* `"any"` ? `any` : `T` *extends* `"unknown"` ? `unknown` : `T` *extends* `"never"` ? `never` : `T`

Defined in: [Validate/type.ts:87](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/type.ts#L87)

## Type Parameters

### T

`T`
