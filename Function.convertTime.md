[umt](../wiki/globals) / convertTime

# Function: convertTime()

> **convertTime**(`value`, `fromUnit`, `toUnit`): `number`

Defined in: [Time/convertTime.ts:25](https://github.com/riya-amemiya/UMT/blob/c84172908b29d2771ffa667140b198476db79508/package/main/src/Time/convertTime.ts#L25)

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
