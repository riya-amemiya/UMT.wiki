[umt](../wiki/globals) / toKelvin

# Function: toKelvin()

> **toKelvin**(`celsius`): `number`

Defined in: [Math/toKelvin.ts:11](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Math/toKelvin.ts#L11)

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
