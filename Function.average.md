[umt](../wiki/globals) / average

# Function: average()

> **average**(`numbers`): `number`

Defined in: [Math/average.ts:13](https://github.com/riya-amemiya/UMT/blob/8fec9ebb9beec73a3c78055e6593ffb67b4cce46/package/main/src/Math/average.ts#L13)

Calculates the arithmetic mean of an array of numbers

## Parameters

### numbers

`number`[]

Array of numbers to average

## Returns

`number`

The arithmetic mean, returns 0 for empty array

## Example

```ts
average([1, 2, 3]); // 2
average([10, 20]); // 15
average([]); // 0
```
