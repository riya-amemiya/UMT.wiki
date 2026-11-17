[umt](../wiki/globals) / isPrimeNumber

# Function: isPrimeNumber()

> **isPrimeNumber**(`n`): `boolean`

Defined in: [Validate/isPrimeNumber.ts:11](https://github.com/riya-amemiya/UMT/blob/d3594f4b9ac0ae4412578532c0a7ca60b78184d7/package/main/src/Validate/isPrimeNumber.ts#L11)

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
