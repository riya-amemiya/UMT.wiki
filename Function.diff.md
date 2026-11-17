[umt](../wiki/globals) / diff

# Function: diff()

> **diff**(`left`, `right`, `unit`): `number`

Defined in: [Date/diff.ts:18](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Date/diff.ts#L18)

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
