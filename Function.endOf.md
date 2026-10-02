[umt](../wiki/globals) / endOf

# Function: endOf()

> **endOf**(`date`, `unit`): `Date`

Defined in: [Date/endOf.ts:14](https://github.com/riya-amemiya/UMT/blob/73d4d578dd105d373c8d81a4f97bad8012cad158/package/main/src/Date/endOf.ts#L14)

Returns a new Date set to the end of the given unit.
Week ends on Saturday at 23:59:59.999.

## Parameters

### date

`Date`

Base date

### unit

[`DateBoundaryUnit`](../wiki/TypeAlias.DateBoundaryUnit)

Boundary unit

## Returns

`Date`

A new Date at the end of the specified unit

## Example

```ts
endOf(new Date("2025-04-15T10:30:00"), "day"); // 2025-04-15T23:59:59.999
endOf(new Date("2025-04-15"), "month"); // 2025-04-30T23:59:59.999
```
