[umt](../wiki/globals) / toCelsius

# Function: toCelsius()

> **toCelsius**(`kelvin`): `number`

Defined in: [Math/toCelsius.ts:11](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/Math/toCelsius.ts#L11)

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
