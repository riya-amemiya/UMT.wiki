[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/bbc06fb73080101b3035f21666a90fb1c67561a2/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
