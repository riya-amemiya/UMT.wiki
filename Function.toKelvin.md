[umt](../wiki/globals) / toKelvin

# Function: toKelvin()

> **toKelvin**(`celsius`): `number`

Defined in: [Math/toKelvin.ts:11](https://github.com/riya-amemiya/UMT/blob/fdbff92e6d668ebdc7879d383123d32f06ddbfef/package/main/src/Math/toKelvin.ts#L11)

Converts temperature from Celsius to Kelvin

## Parameters

### celsius

`number`

Temperature in Celsius

## Returns

`number`

Temperature in Kelvin

## Examples

```ts
toKelvin(26.85); // 300
```

```ts
toKelvin(0); // 273.15
```

```ts
toKelvin(-273.15); // 0 (absolute zero)
```
