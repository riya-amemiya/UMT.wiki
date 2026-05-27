[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/e691e0ef648ea1fb0ea7351351e57dc72a2359f1/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
