[umt](../wiki/globals) / mapSeries

# Function: mapSeries()

> **mapSeries**\<`T`, `U`\>(`items`, `function_`): `Promise`\<`U`[]\>

Defined in: [Async/mapSeries.ts:10](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Async/mapSeries.ts#L10)

Maps over items sequentially, awaiting each async function before the next

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### items

`T`[]

The items to process

### function\_

(`item`, `index`) => `Promise`\<`U`\>

The async mapper

## Returns

`Promise`\<`U`[]\>

Results in the same order as the input items

## Example

```ts
const results = await mapSeries([1, 2, 3], async (n) => n * 2);
// [2, 4, 6]
```
