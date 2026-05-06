[umt](../wiki/globals) / OptionalKeys

# Type Alias: OptionalKeys\<T\>

> **OptionalKeys**\<`T`\> = `{ [K in keyof T]: undefined extends T[K] ? K : never }`\[keyof `T`\]

Defined in: [Validate/type.ts:84](https://github.com/riya-amemiya/UMT/blob/f875048f39b086215607c3cf149ad36bc632e004/package/main/src/Validate/type.ts#L84)

## Type Parameters

### T

`T`
