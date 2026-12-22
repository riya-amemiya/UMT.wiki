[umt](../wiki/globals) / daysInMonth

# Function: daysInMonth()

> **daysInMonth**(`date`): `number`

Defined in: [Date/daysInMonth.ts:12](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/Date/daysInMonth.ts#L12)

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
