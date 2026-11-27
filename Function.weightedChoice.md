[umt](../wiki/globals) / weightedChoice

# Function: weightedChoice()

> **weightedChoice**\<`T`\>(`items`): `T`

Defined in: [Random/weightedChoice.ts:16](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/Random/weightedChoice.ts#L16)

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

## Example

```ts
weightedChoice([{ value: "a", weight: 1 }, { value: "b", weight: 4 }]);
```
