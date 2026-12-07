[umt](../wiki/globals) / percentile

# Function: percentile()

> **percentile**(`array`, `percentile`): `number`

Defined in: [Math/percentile.ts:13](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Math/percentile.ts#L13)

Calculate the nth percentile of values in an array

## Parameters

### array

`number`[]

Array of numbers

### percentile

`number`

Percentile value (0-100)

## Returns

`number`

The percentile value

## Example

```ts
percentile([1, 2, 3, 4, 5], 50); // 3 (50th percentile - median)
percentile([1, 2, 3, 4, 5], 25); // 2 (25th percentile)
percentile([1, 2, 3, 4, 5], 75); // 4 (75th percentile)
```
