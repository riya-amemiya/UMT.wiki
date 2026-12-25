[umt](../wiki/globals) / dayOfWeek

# Function: dayOfWeek()

> **dayOfWeek**\<`T`\>(`properties?`, `timeDifference?`): `number`

Defined in: [Date/dayOfWeek.ts:13](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Date/dayOfWeek.ts#L13)

Get the day of the week

## Type Parameters

### T

`T` *extends* [`MonTypeInt`](../wiki/TypeAlias.MonTypeInt)

## Parameters

### properties?

Object containing year, month, and day

#### day?

[`DayTypeInt`](../wiki/TypeAlias.DayTypeInt)\<`T`\>

#### mon?

`T`

#### year?

`number`

### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt) = `9`

Time difference from UTC in hours (default: 9)

## Returns

`number`

A number representing the day of the week (0 = Sunday, 6 = Saturday)

## Example

```ts
dayOfWeek({ year: 2000, mon: 1, day: 1 });
```
