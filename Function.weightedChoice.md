[umt](../wiki/globals) / weightedChoice

# Function: weightedChoice()

> **weightedChoice**\<`T`\>(`items`): `T`

Defined in: [Random/weightedChoice.ts:21](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Random/weightedChoice.ts#L21)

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
