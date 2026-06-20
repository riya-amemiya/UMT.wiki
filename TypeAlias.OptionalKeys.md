[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/cfb06290b06982bcfe05954bb3519fffd606724d/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
