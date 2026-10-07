[umt](../wiki/globals) / isWeekend

# Function: isWeekend()

> **isWeekend**(`date`): `boolean`

Defined in: [Date/isWeekend.ts:9](https://github.com/riya-amemiya/UMT/blob/7d8a0b8a8497d17798bc6b89dfb84b172d14cb61/package/main/src/Date/isWeekend.ts#L9)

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
