[umt](../wiki/globals) / addBusinessDays

# Function: addBusinessDays()

> **addBusinessDays**(`date`, `amount`, `holidays?`): `Date`

Defined in: [Date/addBusinessDays.ts:44](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Date/addBusinessDays.ts#L44)

Adds business days to a date, skipping weekends and holidays.
The starting date is not counted. A zero amount returns a clone.

## Parameters

### date

`Date`

Base date

### amount

`number`

Business days to add (may be negative)

### holidays?

`Date`[] = `[]`

Optional holiday dates

## Returns

`Date`

A new Date after walking `amount` business days

## Example

```ts
addBusinessDays(new Date(2025, 3, 18), 1); // 2025-04-21 (Monday)
addBusinessDays(new Date(2025, 3, 21), -1); // 2025-04-18 (Friday)
```
