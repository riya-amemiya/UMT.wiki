[umt](../wiki/globals) / weightedChoice

# Function: weightedChoice()

> **weightedChoice**\<`T`\>(`items`): `T`

Defined in: [Random/weightedChoice.ts:16](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Random/weightedChoice.ts#L16)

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
