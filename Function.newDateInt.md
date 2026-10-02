[umt](../wiki/globals) / newDateInt

# Function: newDateInt()

> **newDateInt**\<`T`\>(`year`, `mon`, `day`, `hours?`, `minutes?`, `seconds?`, `milliseconds?`): `Date`

Defined in: [Date/new.ts:26](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Date/new.ts#L26)

Create a new Date object from numeric values

## Type Parameters

### T

`T` *extends* [`MonTypeInt`](../wiki/TypeAlias.MonTypeInt)

## Parameters

### year

`number`

The year

### mon

`T`

The month (1-12)

### day

[`DayTypeInt`](../wiki/TypeAlias.DayTypeInt)\<`T`\>

The day of the month

### hours?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt) = `...`

Hours offset from UTC (defaults to local timezone offset)

### minutes?

[`MinutesTypeInt`](../wiki/TypeAlias.MinutesTypeInt) = `0`

Minutes (0-59)

### seconds?

[`MinutesTypeInt`](../wiki/TypeAlias.MinutesTypeInt) = `0`

Seconds (0-59)

### milliseconds?

[`MillisecondsTypeInt`](../wiki/TypeAlias.MillisecondsTypeInt) = `0`

Milliseconds (0-999)

## Returns

`Date`

Date object

## Example

```ts
newDateInt(2021, 1, 1); // Creates date for January 1, 2021
```
