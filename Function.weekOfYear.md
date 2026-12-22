[umt](../wiki/globals) / weekOfYear

# Function: weekOfYear()

> **weekOfYear**(`date`): `number`

Defined in: [Date/weekOfYear.ts:13](https://github.com/riya-amemiya/UMT/blob/9e8b6838542f4852278faff0b6b881cfca56a5a0/package/main/src/Date/weekOfYear.ts#L13)

Returns the Sunday-start week number of the date's local year.
Week 1 is the Sunday-start week that contains January 1.

## Parameters

### date

`Date`

Date to inspect

## Returns

`number`

Week number starting at 1

## Example

```ts
weekOfYear(new Date(2025, 0, 1)); // 1
weekOfYear(new Date(2025, 0, 5)); // 2
```
