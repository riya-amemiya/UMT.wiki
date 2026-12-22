[umt](../wiki/globals) / format

# Function: format()

> **format**(`date`, `formatString?`): `string`

Defined in: [Date/format.ts:39](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Date/format.ts#L39)

Converts a date to a string according to the specified format pattern.

## Parameters

### date

`Date`

The date object to format

### formatString?

`string` = `"YYYY-MM-DDTHH:mm:ssZ"`

The format pattern string (default: "YYYY-MM-DDTHH:mm:ssZ")

## Returns

`string`

- The formatted date string

## Example

```ts
format(new Date('2025-04-04'), 'YYYY-MM-DD') // Returns "2025-04-04"
format(new Date('2025-04-04T15:30:00'), 'HH:mm') // Returns "15:30"
format(new Date('2025-04-04'), 'MM/DD/YYYY') // Returns "04/04/2025"

Available format tokens:
- YYYY: Full year with at least four digits (e.g., 2025, 0005, -0005)
- YY: Last two digits of the year (e.g., 25, 05), without a sign
- MM: Month with leading zero (01-12)
- M: Month without leading zero (1-12)
- DD: Day with leading zero (01-31)
- D: Day without leading zero (1-31)
- d: Day of week (0-6)
- HH: Hours with leading zero (00-23)
- H: Hours without leading zero (0-23)
- hh: Hours (12-hour) with leading zero (01-12)
- h: Hours (12-hour) without leading zero (1-12)
- mm: Minutes with leading zero (00-59)
- m: Minutes without leading zero (0-59)
- ss: Seconds with leading zero (00-59)
- s: Seconds without leading zero (0-59)
- SSS: Milliseconds with leading zeros (000-999)
- A: AM/PM
- a: am/pm
- Z: Timezone offset (+09:00)
- ZZ: Timezone offset without colon (+0900)

A longer run is split from the left into the longest tokens, as in `parseDate`:
"dd" is "d" twice. A letter that is left over, such as a single "Y", is copied.
```
