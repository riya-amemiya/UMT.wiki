[umt](../wiki/globals) / dayOfWeekSimple

# Function: dayOfWeekSimple()

## Call Signature

> **dayOfWeekSimple**\<`T`\>(`properties?`, `timeDifference?`): `number`

Defined in: [Simple/Date/dayOfWeekSimple.ts:21](https://github.com/riya-amemiya/UMT/blob/ddab613991f324f56275fecf311d8ff553874355/package/main/src/Simple/Date/dayOfWeekSimple.ts#L21)

Get day of the week

### Type Parameters

#### T

`T` *extends* [`MonthsWithout31DaysInt`](../wiki/TypeAlias.MonthsWithout31DaysInt) \| [`MonthsWith31DaysInt`](../wiki/TypeAlias.MonthsWith31DaysInt)

### Parameters

#### properties?

Date in various formats (year, month, day)

##### day?

[`DayTypeInt`](../wiki/TypeAlias.DayTypeInt)\<`T`\>

##### mon?

`T`

##### year?

`number`

#### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt)

Time zone difference in hours (default: 9)

### Returns

`number`

Day of the week (0-6, where 0 is Sunday)

### Example

```ts
dayOfWeekSimple("2000-01-01");
dayOfWeekSimple("2000:01:01");
dayOfWeekSimple("2000/01/01");
dayOfWeekSimple({ year: 2000, mon: 1, day: 1 });
dayOfWeekSimple(new Date(2000, 0, 1));
```

## Call Signature

> **dayOfWeekSimple**\<`T`\>(`properties?`, `timeDifference?`): `number`

Defined in: [Simple/Date/dayOfWeekSimple.ts:31](https://github.com/riya-amemiya/UMT/blob/ddab613991f324f56275fecf311d8ff553874355/package/main/src/Simple/Date/dayOfWeekSimple.ts#L31)

Get day of the week

### Type Parameters

#### T

`T` *extends* `"1"` \| `"10"` \| `"11"` \| `"12"` \| `"2"` \| `"4"` \| `"6"` \| `"9"` \| `"3"` \| `"5"` \| `"7"` \| `"8"`

### Parameters

#### properties?

`Date` \| `` `${number}-${ConvertMonTypeZero<T>}-${DayType<T>}` `` \| `` `${number}:${ConvertMonTypeZero<T>}:${DayType<T>}` `` \| `` `${number}/${ConvertMonTypeZero<T>}/${DayType<T>}` ``

Date in various formats (year, month, day)

#### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt)

Time zone difference in hours (default: 9)

### Returns

`number`

Day of the week (0-6, where 0 is Sunday)

### Example

```ts
dayOfWeekSimple("2000-01-01");
dayOfWeekSimple("2000:01:01");
dayOfWeekSimple("2000/01/01");
dayOfWeekSimple({ year: 2000, mon: 1, day: 1 });
dayOfWeekSimple(new Date(2000, 0, 1));
```
