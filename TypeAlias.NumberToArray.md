[umt](../wiki/globals) / NumberToArray

# Type Alias: NumberToArray\<T, U\>

> **NumberToArray**\<`T`, `U`\> = `U`\[`"length"`\] *extends* `T` ? `U` : `NumberToArray`\<`T`, \[`...U`, `U`\[`"length"`\]\]\>

Defined in: [types/math/numberToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/types/math/numberToArray.ts#L2)

## Type Parameters

### T

`T` *extends* `number`

### U

`U` *extends* `number`[] = \[\]
