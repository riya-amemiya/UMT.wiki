[umt](../wiki/globals) / dayOfWeek

# Function: dayOfWeek()

> **dayOfWeek**\<`T`\>(`properties?`, `timeDifference?`): `number`

Defined in: [Date/dayOfWeek.ts:14](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Date/dayOfWeek.ts#L14)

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
