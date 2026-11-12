[umt](../wiki/globals) / TagToTemplate

# Type Alias: TagToTemplate\<T\>

> **TagToTemplate**\<`T`\> = `T` *extends* `"string"` ? `string` : `T` *extends* `"number"` ? `number` : `T` *extends* `"boolean"` ? `boolean` : `T` *extends* `"bigint"` ? `bigint` : [`ValidateType`](../wiki/TypeAlias.ValidateType)\<`T`\>

Defined in: [Validate/templateLiteral/core.ts:32](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Validate/templateLiteral/core.ts#L32)

## Type Parameters

### T

`T`
