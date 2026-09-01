[umt](../wiki/globals) / isBetween

# Function: isBetween()

> **isBetween**(`date`, `start`, `end`, `unit?`, `inclusivity?`): `boolean`

Defined in: [Date/isBetween.ts:21](https://github.com/riya-amemiya/UMT/blob/89fddcef74aebcdf50f78d9f7ae36c114d9c02aa/package/main/src/Date/isBetween.ts#L21)

Returns true when `date` lies between `start` and `end`.
Without a unit, compares exact timestamps.
With a unit, all three dates are truncated with `startOf` first.
Week boundaries follow Sunday-start local time, matching `startOf`.
Ranges are not swapped: if `start` is after `end`, the result is false.

## Parameters

### date

`Date`

Date to test

### start

`Date`

Range start

### end

`Date`

Range end

### unit?

[`DateBoundaryUnit`](../wiki/TypeAlias.DateBoundaryUnit)

Granularity; omit for exact comparison

### inclusivity?

[`DateInclusivity`](../wiki/TypeAlias.DateInclusivity) = `"()"`

Bound inclusivity

## Returns

`boolean`

True when the date is between the bounds

## Example

```ts
isBetween(new Date(2025, 3, 15), new Date(2025, 3, 10), new Date(2025, 3, 20));
isBetween(start, start, end, undefined, "[]"); // true
```
