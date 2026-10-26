[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:119](https://github.com/riya-amemiya/UMT/blob/ddab613991f324f56275fecf311d8ff553874355/package/main/src/Validate/type.ts#L119)

## Type Parameters

### T

`T`
