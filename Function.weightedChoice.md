[umt](../wiki/globals) / weightedChoice

# Function: weightedChoice()

> **weightedChoice**\<`T`\>(`items`): `T`

Defined in: [Random/weightedChoice.ts:21](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Random/weightedChoice.ts#L21)

Returns a random element using cumulative weights and binary search.
Items with non-positive weights are skipped from the pool.

## Type Parameters

### T

`T`

Element type

## Parameters

### items

readonly [`WeightedItem`](../wiki/Interface.WeightedItem)\<`T`\>[]

Items with non-negative weights

## Returns

`T`

A randomly selected element

## Throws

If no item has a positive weight

## Example

```ts
weightedChoice([{ value: "a", weight: 1 }, { value: "b", weight: 4 }]);
```
