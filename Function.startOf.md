[umt](../wiki/globals) / startOf

# Function: startOf()

> **startOf**(`date`, `unit`): `Date`

Defined in: [Date/startOf.ts:22](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Date/startOf.ts#L22)

Returns a new Date set to the start of the given unit.
Week start is Sunday (day 0).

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
