[umt](../wiki/globals) / omit

# Function: omit()

> **omit**\<`T`, `K`\>(`object`, ...`keys`): `Omit`\<`T`, `K`\>

Defined in: [Object/omit.ts:7](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/Object/omit.ts#L7)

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
