[umt](../wiki/globals) / TagToTemplate

# Type Alias: TagToTemplate\<T\>

> **TagToTemplate**\<`T`\> = `T` *extends* `"string"` ? `string` : `T` *extends* `"number"` ? `number` : `T` *extends* `"boolean"` ? `boolean` : `T` *extends* `"bigint"` ? `bigint` : [`ValidateType`](../wiki/TypeAlias.ValidateType)\<`T`\>

Defined in: [Validate/templateLiteral/core.ts:32](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/templateLiteral/core.ts#L32)

## Type Parameters

### T

`T`
