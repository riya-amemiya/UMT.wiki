[umt](../wiki/globals) / isSame

# Function: isSame()

> **isSame**(`left`, `right`, `unit?`): `boolean`

Defined in: [Date/isSame.ts:18](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Date/isSame.ts#L18)

Returns true when two dates are the same at the given unit granularity.
Without a unit, compares exact timestamps (millisecond precision).
With a unit, both dates are truncated with `startOf` before comparison.
Week boundaries follow Sunday-start local time, matching `startOf`.

## Parameters

### left

`Date`

First date

### right

`Date`

Second date

### unit?

[`DateBoundaryUnit`](../wiki/TypeAlias.DateBoundaryUnit)

Granularity; omit for exact equality

## Returns

`boolean`

True when the dates match at the given granularity

## Example

```ts
isSame(new Date(2025, 3, 15, 1), new Date(2025, 3, 15, 23), "day"); // true
isSame(new Date(2025, 3, 15), new Date(2025, 4, 15), "month"); // false
isSame(new Date(2025, 0, 1), new Date(2025, 0, 1)); // true
```
