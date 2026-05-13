[umt](../wiki/globals) / toKelvin

# Function: toKelvin()

> **toKelvin**(`celsius`): `number`

Defined in: [Math/toKelvin.ts:11](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Math/toKelvin.ts#L11)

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
