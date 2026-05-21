[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/22c2422bf00923101b15ee2961d2ddbe6112cd7c/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
