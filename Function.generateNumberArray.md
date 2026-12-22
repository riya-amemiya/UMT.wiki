[umt](../wiki/globals) / generateNumberArray

# Function: generateNumberArray()

> **generateNumberArray**(`length`, `min?`, `max?`, `random?`): `number`[]

Defined in: [Array/generateNumberArray.ts:21](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/Array/generateNumberArray.ts#L21)

Generates an array of numbers with the specified length
Without random, the values are evenly spaced from min to max. Each of them is
calculated with the decimal values of min and max and rounded once.
With random, every value is a whole number of steps of 1 above the smaller
limit and at most the larger one.

## Parameters

### length

`number`

The length of the array

### min?

`number` = `0`

The minimum value (default: 0)

### max?

`number`

The maximum value (default: length - 1)

### random?

`boolean` = `false`

Whether to generate random values (default: false)

## Returns

`number`[]

Array of numbers

## Examples

```ts
generateNumberArray(5); // [0, 1, 2, 3, 4]
```

```ts
generateNumberArray(5, 10, 14); // [10, 11, 12, 13, 14]
```
