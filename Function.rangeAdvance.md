[umt](../wiki/globals) / rangeAdvance

# Function: rangeAdvance()

> **rangeAdvance**(`start`, `end`, `conditionalExpression?`): `number`[]

Defined in: [Advance/rangeAdvance.ts:16](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Advance/rangeAdvance.ts#L16)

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
