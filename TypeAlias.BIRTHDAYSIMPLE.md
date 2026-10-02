[umt](../wiki/globals) / BIRTHDAYSIMPLE

# Type Alias: BIRTHDAYSIMPLE

> **BIRTHDAYSIMPLE** = \<`T`\>(`birthdays`, `timeDifference?`) => `number`

Defined in: [Simple/Date/birthdaySimple.ts:7](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Simple/Date/birthdaySimple.ts#L7)

## Type Parameters

### T

`T` *extends* [`MonType`](../wiki/TypeAlias.MonType)

## Parameters

### birthdays

`Date` \| `` `${number}-${T}-${DayType<T>}` `` \| `` `${number}:${T}:${DayType<T>}` `` \| `` `${number}/${T}/${DayType<T>}` `` \| \{ `day`: `number`; `mon`: `number`; `year`: `number`; \}

### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt)

## Returns

`number`
