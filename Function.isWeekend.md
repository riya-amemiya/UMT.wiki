[umt](../wiki/globals) / isWeekend

# Function: isWeekend()

> **isWeekend**(`date`): `boolean`

Defined in: [Date/isWeekend.ts:9](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/Date/isWeekend.ts#L9)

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
