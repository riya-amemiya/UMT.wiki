[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/bd64723ecd70a79031af789bae7e299f21e9b116/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
