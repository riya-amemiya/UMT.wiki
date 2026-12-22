[umt](../wiki/globals) / \_ValidateType3

# Type Alias: \_ValidateType3\<T\>

> **\_ValidateType3**\<`T`\> = `T` *extends* `"bigint"` ? `bigint` : `T` *extends* `"any"` ? `any` : `T` *extends* `"unknown"` ? `unknown` : `T` *extends* `"never"` ? `never` : `T`

Defined in: [Validate/type.ts:87](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Validate/type.ts#L87)

## Type Parameters

### T

`T`
