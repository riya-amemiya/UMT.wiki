[umt](../wiki/globals) / randomBoolean

# Function: randomBoolean()

> **randomBoolean**(`probability?`): `boolean`

Defined in: [Random/randomBoolean.ts:9](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Random/randomBoolean.ts#L9)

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
