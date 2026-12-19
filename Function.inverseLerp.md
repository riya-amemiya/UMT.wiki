[umt](../wiki/globals) / inverseLerp

# Function: inverseLerp()

> **inverseLerp**(`start`, `end`, `value`): `number`

Defined in: [Math/inverseLerp.ts:11](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Math/inverseLerp.ts#L11)

Calculates the interpolation factor of a value between two values

## Parameters

### start

`number`

Value that maps to 0

### end

`number`

Value that maps to 1

### value

`number`

Value to locate; values outside the range give factors outside 0..1

## Returns

`number`

(value - start) / (end - start), or 0 when start equals end

## Examples

```ts
inverseLerp(0, 10, 5); // 0.5
```

```ts
inverseLerp(10, 20, 12.5); // 0.25
```

```ts
inverseLerp(5, 5, 7); // 0
```
