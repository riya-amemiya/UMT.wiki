[umt](../wiki/globals) / toCelsius

# Function: toCelsius()

> **toCelsius**(`kelvin`): `number`

Defined in: [Math/toCelsius.ts:11](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Math/toCelsius.ts#L11)

Converts temperature from Kelvin to Celsius

## Parameters

### kelvin

`number`

Temperature in Kelvin

## Returns

`number`

Temperature in Celsius

## Examples

```ts
toCelsius(300); // 26.85
```

```ts
toCelsius(273.15); // 0
```

```ts
toCelsius(0); // -273.15 (absolute zero)
```
