[umt](../wiki/globals) / getDay

# Function: getDay()

> **getDay**\<`T`\>(`day`, `lang?`): [`ArrayToUnion`](../wiki/TypeAlias.ArrayToUnion)\<[`DayList`](../wiki/Interface.DayList)\[`T`\]\>

Defined in: [Date/getDay.ts:29](https://github.com/riya-amemiya/UMT/blob/7416cbd9a934ce99137c1bb5ad3bba71377e15d2/package/main/src/Date/getDay.ts#L29)

Convert a number to a day of the week in the specified language

## Type Parameters

### T

`T` *extends* keyof [`DayList`](../wiki/Interface.DayList)

## Parameters

### day

`number`

Number representing the day (0-6, where 0 is Sunday)

### lang?

`T` = `...`

Language code ('de', 'ko', 'en', 'ja', 'fr')

## Returns

[`ArrayToUnion`](../wiki/TypeAlias.ArrayToUnion)\<[`DayList`](../wiki/Interface.DayList)\[`T`\]\>

Day of the week string in the specified language

## Example

```ts
getDay(0); // Returns "日" (default is Japanese)
getDay(0, "en"); // Returns "Sun"
getDay(1, "fr"); // Returns "Lun"
```
