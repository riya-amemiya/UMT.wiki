[umt](../wiki/globals) / getDay

# Function: getDay()

> **getDay**\<`T`\>(`day`, `lang?`): [`ArrayToUnion`](../wiki/TypeAlias.ArrayToUnion)\<`DayList`\[`T`\]\>

Defined in: [Date/getDay.ts:21](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/Date/getDay.ts#L21)

Convert a number to a day of the week in the specified language

## Type Parameters

### T

`T` *extends* keyof `DayList`

## Parameters

### day

`number`

Number representing the day (0-6, where 0 is Sunday)

### lang?

`T` = `...`

Language code ('de', 'ko', 'en', 'ja', 'fr')

## Returns

[`ArrayToUnion`](../wiki/TypeAlias.ArrayToUnion)\<`DayList`\[`T`\]\>

Day of the week string in the specified language

## Example

```ts
getDay(0); // Returns "日" (default is Japanese)
getDay(0, "en"); // Returns "Sun"
getDay(1, "fr"); // Returns "Lun"
```
