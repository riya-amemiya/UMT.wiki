[umt](../wiki/globals) / getDay

# Function: getDay()

> **getDay**\<`T`\>(`day`, `lang?`): [`ArrayToUnion`](../wiki/TypeAlias.ArrayToUnion)\<`DayList`\[`T`\]\>

Defined in: [Date/getDay.ts:21](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Date/getDay.ts#L21)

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
