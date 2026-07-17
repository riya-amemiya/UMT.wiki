[umt](../wiki/globals) / \_ValidateType3

# Type Alias: \_ValidateType3\<T\>

> **\_ValidateType3**\<`T`\> = `T` *extends* `"bigint"` ? `bigint` : `T` *extends* `"any"` ? `any` : `T` *extends* `"unknown"` ? `unknown` : `T` *extends* `"never"` ? `never` : `T`

Defined in: [Validate/type.ts:87](https://github.com/riya-amemiya/UMT/blob/6b99ed7e299cd3137663834b90ace9cff0fa7b81/package/main/src/Validate/type.ts#L87)

## Type Parameters

### T

`T`
