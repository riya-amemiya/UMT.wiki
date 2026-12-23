[umt](../wiki/globals) / convertTime

# Function: convertTime()

> **convertTime**(`value`, `fromUnit`, `toUnit`): `number`

Defined in: [Time/convertTime.ts:26](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Time/convertTime.ts#L26)

Converts time between different units

## Parameters

### value

`string` \| `number`

Value to convert (string or number). A string is read up to the
end of its leading number.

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

If the value is NaN or a string that starts with no number
