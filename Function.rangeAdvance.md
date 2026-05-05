[umt](../wiki/globals) / rangeAdvance

# Function: rangeAdvance()

> **rangeAdvance**(`start`, `end`, `conditionalExpression?`): `number`[]

Defined in: [Advance/rangeAdvance.ts:15](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Advance/rangeAdvance.ts#L15)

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
