[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/35b2562959c1d55779a272300fe68a62ee48b68d/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
