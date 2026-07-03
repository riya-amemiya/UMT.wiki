[umt](../wiki/globals) / BIRTHDAYSIMPLE

# Type Alias: BIRTHDAYSIMPLE

> **BIRTHDAYSIMPLE** = \<`T`\>(`birthdays`, `timeDifference?`) => `number`

Defined in: [Simple/Date/birthdaySimple.ts:7](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Simple/Date/birthdaySimple.ts#L7)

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
