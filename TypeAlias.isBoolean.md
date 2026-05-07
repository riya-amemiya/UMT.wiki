[umt](../wiki/globals) / isBoolean

# Type Alias: isBoolean\<X\>

> **isBoolean**\<`X`\> = `X` *extends* `number` ? `X` *extends* `0` ? `false` : `true` : `X` *extends* `string` ? `X` *extends* `""` ? `false` : `true` : `X` *extends* `boolean` ? `X` : `X` *extends* `undefined` ? `false` : `X` *extends* `null` ? `false` : `X` *extends* `object` ? `X` *extends* `unknown`[] ? `X` *extends* \[\] ? `false` : `true` : `true` : `X` *extends* (...`arguments_`) => `unknown` ? `false` : `true`

Defined in: [types/logic/isBoolean.ts:2](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/types/logic/isBoolean.ts#L2)

## Type Parameters

### X

`X`
