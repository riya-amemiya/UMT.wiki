[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/9b3c023171de992cfa7ee54716fb6d450675f6b8/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
