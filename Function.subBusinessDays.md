[umt](../wiki/globals) / subBusinessDays

# Function: subBusinessDays()

> **subBusinessDays**(`date`, `amount`, `holidays?`): `Date`

Defined in: [Date/subBusinessDays.ts:14](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Date/subBusinessDays.ts#L14)

Subtracts business days from a date.
Equivalent to addBusinessDays(date, -amount, holidays).

## Parameters

### date

`Date`

Base date

### amount

`number`

Business days to subtract

### holidays?

`Date`[] = `[]`

Optional holiday dates

## Returns

`Date`

A new Date after walking backward `amount` business days

## Example

```ts
subBusinessDays(new Date(2025, 3, 21), 1); // 2025-04-18 (Friday)
```
