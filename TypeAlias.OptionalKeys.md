[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/d121eea5ae51eeaad6cdf6724f880fa7fedf6758/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
