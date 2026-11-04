[umt](../wiki/globals) / TagToTemplate

# Type Alias: TagToTemplate\<T\>

> **TagToTemplate**\<`T`\> = `T` *extends* `"string"` ? `string` : `T` *extends* `"number"` ? `number` : `T` *extends* `"boolean"` ? `boolean` : `T` *extends* `"bigint"` ? `bigint` : [`ValidateType`](../wiki/TypeAlias.ValidateType)\<`T`\>

Defined in: [Validate/templateLiteral/core.ts:32](https://github.com/riya-amemiya/UMT/blob/b28d35480d3ac8e3e5904292999b8db056b366de/package/main/src/Validate/templateLiteral/core.ts#L32)

## Type Parameters

### T

`T`
