[umt](../wiki/globals) / newDateString

# Function: newDateString()

> **newDateString**\<`T`\>(`date`, `hours?`, `minutes?`, `seconds?`, `milliseconds?`, `timeDifference?`): `Date`

Defined in: [Date/new.ts:58](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Date/new.ts#L58)

Create a new Date object from a string date and time components

## Type Parameters

### T

`T` *extends* [`MonTypeZero`](../wiki/TypeAlias.MonTypeZero)

## Parameters

### date

`` `${number}-${T}-${DayType<T>}` ``

Date string in format "YYYY-MM-DD"

### hours?

[`HoursType`](../wiki/TypeAlias.HoursType) = `"00"`

Hours in "HH" format (00-23)

### minutes?

[`MinutesType`](../wiki/TypeAlias.MinutesType) = `"00"`

Minutes in "mm" format (00-59)

### seconds?

[`MinutesType`](../wiki/TypeAlias.MinutesType) = `"00"`

Seconds in "ss" format (00-59)

### milliseconds?

[`MillisecondsType`](../wiki/TypeAlias.MillisecondsType) = `"000"`

Milliseconds in "mmm" format (000-999)

### timeDifference?

[`HoursType`](../wiki/TypeAlias.HoursType) = `"00"`

Timezone offset in "HH" format (e.g., "09" for UTC+9)

## Returns

`Date`

Date object

## Example

```ts
newDateString("2021-01-01"); // Creates date for January 1, 2021 00:00:00
```
