[umt](../wiki/globals) / randomBoolean

# Function: randomBoolean()

> **randomBoolean**(`probability?`): `boolean`

Defined in: [Random/randomBoolean.ts:9](https://github.com/riya-amemiya/UMT/blob/d3c359ad4882fe28fbfd77dd023794bb7a3f90bf/package/main/src/Random/randomBoolean.ts#L9)

Returns a random boolean. The probability of `true` defaults to 0.5.

## Parameters

### probability?

`number` = `0.5`

Probability of returning true (0..1)

## Returns

`boolean`

Random boolean

## Example

```ts
randomBoolean(); // true or false equally
randomBoolean(0.9); // true ~90% of the time
```
