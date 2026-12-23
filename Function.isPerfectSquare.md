[umt](../wiki/globals) / isPerfectSquare

# Function: isPerfectSquare()

> **isPerfectSquare**(`number_`): `boolean`

Defined in: [Validate/isPerfectSquare.ts:11](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Validate/isPerfectSquare.ts#L11)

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
