[umt](../wiki/globals) / ConstructNestedObject

# Type Alias: ConstructNestedObject\<P, V\>

> **ConstructNestedObject**\<`P`, `V`\> = `P` *extends* `` `${infer Key}.${infer Rest}` `` ? `{ [K in Key]: ConstructNestedObject<Rest, V> }` : `{ [K in P]: V }`

Defined in: [types/object/pickDeep.ts:20](https://github.com/riya-amemiya/UMT/blob/17098e0ec7a062b060135007e50ff5f21898f100/package/main/src/types/object/pickDeep.ts#L20)

## Type Parameters

### P

`P` *extends* `string`

### V

`V`
