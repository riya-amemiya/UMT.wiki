[umt](../wiki/globals) / startOf

# Function: startOf()

> **startOf**(`date`, `unit`): `Date`

Defined in: [Date/startOf.ts:34](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Date/startOf.ts#L34)

Returns a new Date set to the start of the given unit.
Week start is Sunday (day 0).
An hour that occurs twice when a clock is turned back counts as two hours.

## Parameters

### date

`Date`

Base date

### unit

[`DateBoundaryUnit`](../wiki/TypeAlias.DateBoundaryUnit)

Boundary unit

## Returns

`Date`

A new Date at the start of the specified unit

## Example

```ts
startOf(new Date("2025-04-15T10:30:00"), "day"); // 2025-04-15T00:00:00
startOf(new Date("2025-04-15"), "month"); // 2025-04-01T00:00:00
```
