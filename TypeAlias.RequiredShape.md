[umt](../wiki/globals) / RequiredShape

# Type Alias: RequiredShape\<T\>

> **RequiredShape**\<`T`\> = `{ [K in keyof T]: UnwrapOptional<T[K]> extends ObjectShape[string] ? UnwrapOptional<T[K]> : T[K] }`

Defined in: [Validate/object/required.ts:20](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/Validate/object/required.ts#L20)

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
