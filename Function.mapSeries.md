[umt](../wiki/globals) / mapSeries

# Function: mapSeries()

> **mapSeries**\<`T`, `U`\>(`items`, `function_`): `Promise`\<`U`[]\>

Defined in: [Async/mapSeries.ts:10](https://github.com/riya-amemiya/UMT/blob/436cbc6122a6427bc8e1b76bc9821349f225a3b7/package/main/src/Async/mapSeries.ts#L10)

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
