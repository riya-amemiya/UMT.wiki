[umt](../wiki/globals) / NumberToArray

# Type Alias: NumberToArray\<T, U\>

> **NumberToArray**\<`T`, `U`\> = `U`\[`"length"`\] *extends* `T` ? `U` : `NumberToArray`\<`T`, \[`...U`, `U`\[`"length"`\]\]\>

Defined in: [types/math/numberToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/6dc546f9d6342d233c103ece23d3feec302f46c0/package/main/src/types/math/numberToArray.ts#L2)

## Type Parameters

### T

`T` *extends* `number`

### U

`U` *extends* `number`[] = \[\]
