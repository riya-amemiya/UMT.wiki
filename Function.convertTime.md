[umt](../wiki/globals) / convertTime

# Function: convertTime()

> **convertTime**(`value`, `fromUnit`, `toUnit`): `number`

Defined in: [Time/convertTime.ts:25](https://github.com/riya-amemiya/UMT/blob/8686c5a1a53d988070334ac68f22bc5344cc437e/package/main/src/Time/convertTime.ts#L25)

Converts time between different units

## Parameters

### value

`string` \| `number`

Value to convert (string or number)

### fromUnit

[`TimeUnit`](../wiki/TypeAlias.TimeUnit) \| [`TimeUnitShort`](../wiki/TypeAlias.TimeUnitShort)

Source time unit

### toUnit

[`TimeUnit`](../wiki/TypeAlias.TimeUnit) \| [`TimeUnitShort`](../wiki/TypeAlias.TimeUnitShort)

Target time unit

## Returns

`number`

Converted value (number)

## Throws

If the input value is invalid
