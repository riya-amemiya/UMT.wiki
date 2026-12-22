[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
