[umt](../wiki/globals) / daysInMonth

# Function: daysInMonth()

> **daysInMonth**(`date`): `number`

Defined in: [Date/daysInMonth.ts:12](https://github.com/riya-amemiya/UMT/blob/10470cc0be8fb7d1f286ac98295eb6c8bfa08229/package/main/src/Date/daysInMonth.ts#L12)

Returns the number of days in the local-time month of the given date.
Leap years follow the Gregorian calendar (February has 29 days).

## Parameters

### date

`Date`

Any date within the month

## Returns

`number`

Number of days in that month (28-31), or NaN for an invalid date

## Example

```ts
daysInMonth(new Date(2025, 0, 15)); // 31
daysInMonth(new Date(2024, 1, 1)); // 29
daysInMonth(new Date(2025, 1, 1)); // 28
```
