[umt](../wiki/globals) / UnwrapOptional

# Type Alias: UnwrapOptional\<V\>

> **UnwrapOptional**\<`V`\> = `V` *extends* [`OptionalValidator`](../wiki/TypeAlias.OptionalValidator)\<infer Inner, infer R\> ? (`value`) => [`WithoutUndefinedReturn`](../wiki/TypeAlias.WithoutUndefinedReturn)\<`R`\> : `V` *extends* [`NullableValidator`](../wiki/TypeAlias.NullableValidator)\<infer Inner, infer R\> ? [`UndefinedReturn`](../wiki/Interface.UndefinedReturn) *extends* `R` ? [`NullableValidator`](../wiki/TypeAlias.NullableValidator)\<[`WithoutUndefinedInput`](../wiki/TypeAlias.WithoutUndefinedInput)\<`Inner`, `R`\>, [`WithoutUndefinedReturn`](../wiki/TypeAlias.WithoutUndefinedReturn)\<`R`\>\> : `V` : `V`

Defined in: [Validate/object/required.ts:36](https://github.com/riya-amemiya/UMT/blob/e7a85fdc1edefe8dcaa7933c2bdbfa078a783bd1/package/main/src/Validate/object/required.ts#L36)

## Type Parameters

### V

`V`
