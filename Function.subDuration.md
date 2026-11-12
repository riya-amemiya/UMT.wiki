[umt](../wiki/globals) / subDuration

# Function: subDuration()

> **subDuration**(`date`, `amount`, `unit`): `Date`

Defined in: [Date/subDuration.ts:15](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Date/subDuration.ts#L15)

Subtracts a duration from a date and returns a new Date.
Equivalent to addDuration(date, -amount, unit).

## Parameters

### date

`Date`

Base date

### amount

`number`

Amount to subtract

### unit

[`DurationUnit`](../wiki/TypeAlias.DurationUnit)

Unit of the amount

## Returns

`Date`

A new Date with the duration subtracted

## Example

```ts
subDuration(new Date("2025-03-31"), 1, "M"); // 2025-02-28
```
