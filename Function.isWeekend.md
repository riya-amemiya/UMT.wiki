[umt](../wiki/globals) / isWeekend

# Function: isWeekend()

> **isWeekend**(`date`): `boolean`

Defined in: [Date/isWeekend.ts:9](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Date/isWeekend.ts#L9)

Returns true when the given date is Saturday or Sunday.

## Parameters

### date

`Date`

The date to check

## Returns

`boolean`

True if Saturday or Sunday, false otherwise

## Example

```ts
isWeekend(new Date("2025-04-19")); // true (Saturday)
isWeekend(new Date("2025-04-21")); // false (Monday)
```
