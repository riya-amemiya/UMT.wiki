[umt](../wiki/globals) / clamp

# Function: clamp()

> **clamp**(`value`, `min`, `max`): `number`

Defined in: [Math/clamp.ts:16](https://github.com/riya-amemiya/UMT/blob/98c94577ded278a7d31379e1d80499b366b4a8e4/package/main/src/Math/clamp.ts#L16)

Clamps a number between a minimum and maximum value.

## Parameters

### value

`number`

The number to clamp.

### min

`number`

The minimum bound.

### max

`number`

The maximum bound.

## Returns

`number`

The clamped number.

## Example

```typescript
clamp(5, 0, 10);   // 5
clamp(-3, 0, 10);  // 0
clamp(15, 0, 10);  // 10
```
