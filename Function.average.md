[umt](../wiki/globals) / average

# Function: average()

> **average**(`numbers`): `number`

Defined in: [Math/average.ts:13](https://github.com/riya-amemiya/UMT/blob/b9db4963576a0bd298997e026b04dffea7eb905a/package/main/src/Math/average.ts#L13)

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
