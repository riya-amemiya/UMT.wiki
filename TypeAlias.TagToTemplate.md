[umt](../wiki/globals) / TagToTemplate

# Type Alias: TagToTemplate\<T\>

> **TagToTemplate**\<`T`\> = `T` *extends* `"string"` ? `string` : `T` *extends* `"number"` ? `number` : `T` *extends* `"boolean"` ? `boolean` : `T` *extends* `"bigint"` ? `bigint` : [`ValidateType`](../wiki/TypeAlias.ValidateType)\<`T`\>

Defined in: [Validate/templateLiteral/core.ts:32](https://github.com/riya-amemiya/UMT/blob/2f97d2910a2484836a0fb7a399ca740049acca24/package/main/src/Validate/templateLiteral/core.ts#L32)

## Type Parameters

### T

`T`
