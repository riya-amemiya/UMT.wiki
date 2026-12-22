[umt](../wiki/globals) / uniqBy

# Function: uniqBy()

> **uniqBy**\<`T`, `K`\>(`array`, `selector`): `T`

Defined in: [Array/uniqBy.ts:9](https://github.com/riya-amemiya/UMT/blob/7bdb24984498750dbf71ae5d5b8be21cd4bd9035/package/main/src/Array/uniqBy.ts#L9)

Removes duplicate values from an array based on a selector function

## Type Parameters

### T

`T` *extends* `unknown`[]

### K

`K`

## Parameters

### array

`T`

The array to process

### selector

(`item`) => `K`

Function that returns the value to compare for uniqueness

## Returns

`T`

A new array with unique values based on the selector
