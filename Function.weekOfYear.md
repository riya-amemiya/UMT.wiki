[umt](../wiki/globals) / weekOfYear

# Function: weekOfYear()

> **weekOfYear**(`date`): `number`

Defined in: [Date/weekOfYear.ts:13](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Date/weekOfYear.ts#L13)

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
