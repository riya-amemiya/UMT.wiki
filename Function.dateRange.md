[umt](../wiki/globals) / dateRange

# Function: dateRange()

> **dateRange**(`startDate`, `endDate`): `Date`[]

Defined in: [Date/dateRange.ts:13](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Date/dateRange.ts#L13)

Generate an array containing all dates between the specified start and end dates.

## Parameters

### startDate

`Date`

The start date of the range

### endDate

`Date`

The end date of the range

## Returns

`Date`[]

An array of Date objects from startDate to endDate (inclusive)

## Example

```ts
dateRange(new Date('2025-01-01'), new Date('2025-01-03'))
// Returns array of dates: [2025-01-01, 2025-01-02, 2025-01-03]
```
