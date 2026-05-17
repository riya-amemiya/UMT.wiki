[umt](../wiki/globals) / isPerfectSquare

# Function: isPerfectSquare()

> **isPerfectSquare**(`number_`): `boolean`

Defined in: [Validate/isPerfectSquare.ts:11](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Validate/isPerfectSquare.ts#L11)

Determines if a given integer is a perfect square

## Parameters

### number\_

`number`

Integer to check

## Returns

`boolean`

true if the number is a perfect square, false otherwise

## Example

```ts
isPerfectSquare(16); // true
isPerfectSquare(25); // true
isPerfectSquare(10); // false
isPerfectSquare(-4); // false
isPerfectSquare(2.25); // false (non-integer input)
```
