[umt](../wiki/globals) / addDuration

# Function: addDuration()

> **addDuration**(`date`, `amount`, `unit`): `Date`

Defined in: [Date/addDuration.ts:17](https://github.com/riya-amemiya/UMT/blob/7d8e5411dad49f806c3a3775ad8a230c335838b1/package/main/src/Date/addDuration.ts#L17)

Adds a duration to a date and returns a new Date.
Calendar-aware for "M" (months) and "y" (years), so end-of-month
is preserved (e.g. Jan 31 + 1 month = Feb 28/29).

## Parameters

### date

`Date`

Base date

### amount

`number`

Amount to add (can be negative)

### unit

[`DurationUnit`](../wiki/TypeAlias.DurationUnit)

Unit of the amount

## Returns

`Date`

A new Date with the duration added

## Example

```ts
addDuration(new Date("2025-01-31"), 1, "M"); // 2025-02-28
addDuration(new Date("2025-01-01"), 7, "d"); // 2025-01-08
```
