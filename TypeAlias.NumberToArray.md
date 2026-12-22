[umt](../wiki/globals) / NumberToArray

# Type Alias: NumberToArray\<T, U\>

> **NumberToArray**\<`T`, `U`\> = `U`\[`"length"`\] *extends* `T` ? `U` : `NumberToArray`\<`T`, \[`...U`, `U`\[`"length"`\]\]\>

Defined in: [types/math/numberToArray.ts:2](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/types/math/numberToArray.ts#L2)

## Type Parameters

### T

`T` *extends* `number`

### U

`U` *extends* `number`[] = \[\]
