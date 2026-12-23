[umt](../wiki/globals) / NumberToArray

# Type Alias: NumberToArray\<T, U\>

> **NumberToArray**\<`T`, `U`\> = `U`\[`"length"`\] *extends* `T` ? `U` : `NumberToArray`\<`T`, \[`...U`, `U`\[`"length"`\]\]\>

Defined in: [types/math/numberToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/types/math/numberToArray.ts#L2)

## Type Parameters

### T

`T` *extends* `number`

### U

`U` *extends* `number`[] = \[\]
