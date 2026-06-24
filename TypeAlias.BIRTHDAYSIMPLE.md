[umt](../wiki/globals) / BIRTHDAYSIMPLE

# Type Alias: BIRTHDAYSIMPLE

> **BIRTHDAYSIMPLE** = \<`T`\>(`birthdays`, `timeDifference?`) => `number`

Defined in: [Simple/Date/birthdaySimple.ts:7](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Simple/Date/birthdaySimple.ts#L7)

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
