[umt](../wiki/globals) / omit

# Function: omit()

> **omit**\<`T`, `K`\>(`object`, ...`keys`): `Omit`\<`T`, `K`\>

Defined in: [Object/omit.ts:7](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Object/omit.ts#L7)

Creates an object without the specified keys

## Type Parameters

### T

`T` *extends* `object`

### K

`K` *extends* `string` \| `number` \| `symbol`

## Parameters

### object

`T`

The source object

### keys

...(keyof `T`)[]

The keys to omit

## Returns

`Omit`\<`T`, `K`\>

A new object without the specified keys
