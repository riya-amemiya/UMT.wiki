[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/70f342cef70fbf31888075901a96bc32b0bdfc95/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
