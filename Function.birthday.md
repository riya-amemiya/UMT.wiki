[umt](../wiki/globals) / birthday

# Function: birthday()

> **birthday**\<`T`\>(`year`, `mon`, `day`, `timeDifference?`): `number`

Defined in: [Date/birthday.ts:15](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Date/birthday.ts#L15)

Calculate age based on birthdate

## Type Parameters

### T

`T` *extends* [`MonTypeInt`](../wiki/TypeAlias.MonTypeInt)

## Parameters

### year

`number`

Birth year

### mon

`T`

Birth month (1-12)

### day

[`DayTypeInt`](../wiki/TypeAlias.DayTypeInt)\<`T`\>

Birth day

### timeDifference?

[`HoursTypeInt`](../wiki/TypeAlias.HoursTypeInt) = `9`

Time difference from UTC in hours

## Returns

`number`

Age in years

## Example

```ts
birthday(2000, 1, 1); // Returns age of someone born on Jan 1, 2000
```
