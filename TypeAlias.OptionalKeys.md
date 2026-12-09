[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/73fecef22d2d2625026cc19f857764610ffc138a/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
