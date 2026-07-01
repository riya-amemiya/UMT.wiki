[umt](../wiki/globals) / birthday

# Function: birthday()

> **birthday**\<`T`\>(`year`, `mon`, `day`, `timeDifference?`): `number`

Defined in: [Date/birthday.ts:15](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Date/birthday.ts#L15)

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
