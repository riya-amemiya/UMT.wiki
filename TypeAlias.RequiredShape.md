[umt](../wiki/globals) / RequiredShape

# Type Alias: RequiredShape\<T\>

> **RequiredShape**\<`T`\> = `{ [K in keyof T]: UnwrapOptional<T[K]> extends ObjectShape[string] ? UnwrapOptional<T[K]> : T[K] }`

Defined in: [Validate/object/required.ts:20](https://github.com/riya-amemiya/UMT/blob/ee970310342edbd08457dafffe4517efe004d3c2/package/main/src/Validate/object/required.ts#L20)

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
