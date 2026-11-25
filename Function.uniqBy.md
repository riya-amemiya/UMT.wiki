[umt](../wiki/globals) / uniqBy

# Function: uniqBy()

> **uniqBy**\<`T`, `K`\>(`array`, `selector`): `T`

Defined in: [Array/uniqBy.ts:9](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Array/uniqBy.ts#L9)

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
