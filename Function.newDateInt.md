[umt](../wiki/globals) / newDateInt

# Function: newDateInt()

> **newDateInt**\<`T`\>(`year`, `mon`, `day`, `hours?`, `minutes?`, `seconds?`, `milliseconds?`): `Date`

Defined in: [Date/new.ts:27](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Date/new.ts#L27)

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

Local hour of the day (0-23, defaults to the current UTC offset
of the local timezone, or 0 where that offset is negative)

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
