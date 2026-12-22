[umt](../wiki/globals) / NumberToArray

# Type Alias: NumberToArray\<T, U\>

> **NumberToArray**\<`T`, `U`\> = `U`\[`"length"`\] *extends* `T` ? `U` : `NumberToArray`\<`T`, \[`...U`, `U`\[`"length"`\]\]\>

Defined in: [types/math/numberToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/types/math/numberToArray.ts#L2)

## Type Parameters

### T

`T` *extends* `number`

### U

`U` *extends* `number`[] = \[\]
