[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/c361bda42fc03cdff1e804ad7855acbdf2f12989/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
