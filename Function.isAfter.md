[umt](../wiki/globals) / isAfter

# Function: isAfter()

> **isAfter**(`date`, `compare`, `unit?`): `boolean`

Defined in: [Date/isAfter.ts:18](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Date/isAfter.ts#L18)

Returns true when `date` is strictly after `compare` at the given unit granularity.
Without a unit, compares exact timestamps (millisecond precision).
With a unit, both dates are truncated with `startOf` before comparison.
Week boundaries follow Sunday-start local time, matching `startOf`.

## Parameters

### date

`Date`

Date to test

### compare

`Date`

Date to compare against

### unit?

[`DateBoundaryUnit`](../wiki/TypeAlias.DateBoundaryUnit)

Granularity; omit for exact comparison

## Returns

`boolean`

True when `date` is after `compare`

## Example

```ts
isAfter(new Date(2025, 3, 16), new Date(2025, 3, 15)); // true
isAfter(new Date(2025, 3, 15, 23), new Date(2025, 3, 15, 1), "day"); // false
isAfter(new Date(2025, 4, 1), new Date(2025, 3, 30), "month"); // true
```
