[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/664fd7e69eae1ec418aa890264ad9672ca3a68e4/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
