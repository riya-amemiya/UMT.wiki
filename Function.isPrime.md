[umt](../wiki/globals) / isPrime

# Function: isPrime()

> **isPrime**(`n`): `boolean`

Defined in: [Math/isPrime.ts:10](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Math/isPrime.ts#L10)

Determines whether a number is prime using 6k +/- 1 trial division

## Parameters

### n

`number`

Number to check

## Returns

`boolean`

true if n is a prime integer; false for non-integers, NaN, Infinity, and numbers below 2

## Examples

```ts
isPrime(2); // true
```

```ts
isPrime(97); // true
```

```ts
isPrime(91); // false
```

```ts
isPrime(7.5); // false
```
