[umt](../wiki/globals) / RequiredShape

# Type Alias: RequiredShape\<T\>

> **RequiredShape**\<`T`\> = `{ [K in keyof T]: UnwrapOptional<T[K]> extends ObjectShape[string] ? UnwrapOptional<T[K]> : T[K] }`

Defined in: [Validate/object/required.ts:48](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/Validate/object/required.ts#L48)

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/TypeAlias.ObjectShape)
