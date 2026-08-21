[umt](../wiki/globals) / weekOfYear

# Function: weekOfYear()

> **weekOfYear**(`date`): `number`

Defined in: [Date/weekOfYear.ts:13](https://github.com/riya-amemiya/UMT/blob/2cb22a238a6a468880012f92ba124a3f935f36e7/package/main/src/Date/weekOfYear.ts#L13)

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
