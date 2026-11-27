[umt](../wiki/globals) / diff

# Function: diff()

> **diff**(`left`, `right`, `unit`): `number`

Defined in: [Date/diff.ts:18](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/Date/diff.ts#L18)

Returns the difference between two dates in the given unit, truncated toward zero.
Calendar-aware for "M" (months) and "y" (years).

## Parameters

### left

`Date`

End date

### right

`Date`

Start date

### unit

[`DurationUnit`](../wiki/TypeAlias.DurationUnit)

Unit of the result

## Returns

`number`

The difference, truncated toward zero

## Example

```ts
diff(new Date("2025-12-31"), new Date("2025-01-01"), "d"); // 364
diff(new Date("2026-01-01"), new Date("2025-01-01"), "y"); // 1
```
