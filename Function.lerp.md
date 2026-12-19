[umt](../wiki/globals) / lerp

# Function: lerp()

> **lerp**(`start`, `end`, `t`): `number`

Defined in: [Math/lerp.ts:11](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Math/lerp.ts#L11)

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
