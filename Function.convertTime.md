[umt](../wiki/globals) / convertTime

# Function: convertTime()

> **convertTime**(`value`, `fromUnit`, `toUnit`): `number`

Defined in: [Time/convertTime.ts:25](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Time/convertTime.ts#L25)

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
