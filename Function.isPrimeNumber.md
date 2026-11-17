[umt](../wiki/globals) / isPrimeNumber

# Function: isPrimeNumber()

> **isPrimeNumber**(`n`): `boolean`

Defined in: [Validate/isPrimeNumber.ts:11](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Validate/isPrimeNumber.ts#L11)

Determines if a number is prime

## Parameters

### n

`number`

Number to check (must be an integer)

## Returns

`boolean`

true if the number is prime, false otherwise

## Example

```ts
isPrimeNumber(2); // true
isPrimeNumber(17); // true
isPrimeNumber(4); // false
isPrimeNumber(1); // false
isPrimeNumber(-3); // false
```
