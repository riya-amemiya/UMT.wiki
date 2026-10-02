[umt](../wiki/globals) / generateNumberArray

# Function: generateNumberArray()

> **generateNumberArray**(`length`, `min?`, `max?`, `random?`): `number`[]

Defined in: [Array/generateNumberArray.ts:16](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Array/generateNumberArray.ts#L16)

Generates an array of numbers with the specified length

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
