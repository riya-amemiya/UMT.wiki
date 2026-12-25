[umt](../wiki/globals) / UnwrapOptional

# Type Alias: UnwrapOptional\<V\>

> **UnwrapOptional**\<`V`\> = `V` *extends* [`OptionalValidator`](../wiki/TypeAlias.OptionalValidator)\<infer Inner, infer R\> ? (`value`) => [`WithoutUndefinedReturn`](../wiki/TypeAlias.WithoutUndefinedReturn)\<`R`\> : `V` *extends* [`NullableValidator`](../wiki/TypeAlias.NullableValidator)\<infer Inner, infer R\> ? [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) *extends* `R` ? [`NullableValidator`](../wiki/TypeAlias.NullableValidator)\<[`WithoutUndefinedInput`](../wiki/TypeAlias.WithoutUndefinedInput)\<`Inner`, `R`\>, [`WithoutUndefinedReturn`](../wiki/TypeAlias.WithoutUndefinedReturn)\<`R`\>\> : `V` : `V`

Defined in: [Validate/object/required.ts:36](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Validate/object/required.ts#L36)

## Type Parameters

### V

`V`
