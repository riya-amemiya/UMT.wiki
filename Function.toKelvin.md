[umt](../wiki/globals) / toKelvin

# Function: toKelvin()

> **toKelvin**(`celsius`): `number`

Defined in: [Math/toKelvin.ts:11](https://github.com/riya-amemiya/UMT/blob/5a488e8a789a2158af86bc5d93cbf0d91798653f/package/main/src/Math/toKelvin.ts#L11)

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
