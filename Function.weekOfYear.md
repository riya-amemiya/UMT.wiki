[umt](../wiki/globals) / weekOfYear

# Function: weekOfYear()

> **weekOfYear**(`date`): `number`

Defined in: [Date/weekOfYear.ts:13](https://github.com/riya-amemiya/UMT/blob/de39a421c1f71feb187af685b9f2e12baa82d3ac/package/main/src/Date/weekOfYear.ts#L13)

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
