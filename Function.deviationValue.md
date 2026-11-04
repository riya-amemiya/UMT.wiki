[umt](../wiki/globals) / deviationValue

# Function: deviationValue()

> **deviationValue**(`value`, `averageValue`, `standardDeviationValue`): `number`

Defined in: [Math/deviationValue.ts:9](https://github.com/riya-amemiya/UMT/blob/03e8174cda917a11c0b60e86426f3b6f68f71f23/package/main/src/Math/deviationValue.ts#L9)

Calculate standard score (deviation value)

## Parameters

### value

`number`

Current value

### averageValue

`number`

Mean value

### standardDeviationValue

`number`

Standard deviation

## Returns

`number`

Standard score (where 50 is average, each standard deviation is worth 10 points)

## Example

```ts
deviationValue(10, 5, 2); // 75
```
