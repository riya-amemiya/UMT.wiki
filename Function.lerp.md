[umt](../wiki/globals) / lerp

# Function: lerp()

> **lerp**(`start`, `end`, `t`): `number`

Defined in: [Math/lerp.ts:11](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Math/lerp.ts#L11)

Linearly interpolates between two values

## Parameters

### start

`number`

Value returned when t is 0

### end

`number`

Value returned when t is 1

### t

`number`

Interpolation factor; values outside 0..1 extrapolate

## Returns

`number`

start + (end - start) * t

## Examples

```ts
lerp(0, 10, 0.5); // 5
```

```ts
lerp(10, 20, 0.25); // 12.5
```

```ts
lerp(0, 10, 2); // 20
```
