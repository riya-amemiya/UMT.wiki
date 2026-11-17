[umt](../wiki/globals) / randomBoolean

# Function: randomBoolean()

> **randomBoolean**(`probability?`): `boolean`

Defined in: [Random/randomBoolean.ts:9](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Random/randomBoolean.ts#L9)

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
