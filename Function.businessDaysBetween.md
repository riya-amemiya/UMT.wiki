[umt](../wiki/globals) / businessDaysBetween

# Function: businessDaysBetween()

> **businessDaysBetween**(`start`, `end`, `holidays?`): `number`

Defined in: [Date/businessDaysBetween.ts:25](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/Date/businessDaysBetween.ts#L25)

Counts business days from `start` to `end`, using the same definition as
`isBusinessDay` (weekdays that are not listed holidays).
Days are compared by local calendar date; the time of day is ignored.
The start day is excluded and the end day is included, so the result is the
inverse of `addBusinessDays`: when `end` is a business day,
`addBusinessDays(start, businessDaysBetween(start, end, holidays), holidays)`
lands on the calendar day of `end`.
When `end` is before `start`, the result is negative (the start day is still
excluded and the end day is still included).

## Parameters

### start

`Date`

Start date (excluded)

### end

`Date`

End date (included)

### holidays?

`Date`[] = `[]`

Optional holiday dates

## Returns

`number`

Signed number of business days between the dates

## Example

```ts
businessDaysBetween(new Date(2025, 3, 18), new Date(2025, 3, 21)); // 1 (Fri -> Mon)
businessDaysBetween(new Date(2025, 3, 21), new Date(2025, 3, 25)); // 4 (Mon -> Fri)
businessDaysBetween(new Date(2025, 3, 21), new Date(2025, 3, 18)); // -1
```
