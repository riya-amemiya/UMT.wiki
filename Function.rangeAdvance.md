[umt](../wiki/globals) / rangeAdvance

# Function: rangeAdvance()

> **rangeAdvance**(`start`, `end`, `conditionalExpression?`): `number`[]

Defined in: [Advance/rangeAdvance.ts:16](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/Advance/rangeAdvance.ts#L16)

Returns an array of numbers that satisfy the conditional expression

## Parameters

### start

`number`

Starting number

### end

`number`

Ending number (exclusive)

### conditionalExpression?

(`number_`) => `boolean`

Function that determines which numbers to include

## Returns

`number`[]

Array of numbers that satisfy the conditional expression

## Example

```ts
rangeAdvance(1, 10, (number) => number % 2 === 0); // [2, 4, 6, 8]
```
