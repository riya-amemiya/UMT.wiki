[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/03e8174cda917a11c0b60e86426f3b6f68f71f23/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
