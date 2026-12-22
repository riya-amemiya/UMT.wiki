[umt](../wiki/globals) / addDuration

# Function: addDuration()

> **addDuration**(`date`, `amount`, `unit`): `Date`

Defined in: [Date/addDuration.ts:18](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Date/addDuration.ts#L18)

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
