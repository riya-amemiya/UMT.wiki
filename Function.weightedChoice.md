[umt](../wiki/globals) / weightedChoice

# Function: weightedChoice()

> **weightedChoice**\<`T`\>(`items`): `T`

Defined in: [Random/weightedChoice.ts:16](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Random/weightedChoice.ts#L16)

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
