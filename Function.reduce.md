[umt](../wiki/globals) / reduce

# Function: reduce()

> **reduce**(`x`, `y`): \{ `gcd?`: `undefined`; `x`: `number`; `y`: `number`; \} \| \{ `gcd`: `number`; `x`: `number`; `y`: `number`; \}

Defined in: [Math/reduce.ts:14](https://github.com/riya-amemiya/UMT/blob/89fddcef74aebcdf50f78d9f7ae36c114d9c02aa/package/main/src/Math/reduce.ts#L14)

Reduces a fraction to its lowest terms

## Parameters

### x

`number`

Numerator

### y

`number`

Denominator

## Returns

\{ `gcd?`: `undefined`; `x`: `number`; `y`: `number`; \} \| \{ `gcd`: `number`; `x`: `number`; `y`: `number`; \}

Reduced fraction and the GCD

## Example

```ts
reduce(2, 4); // {x: 1, y: 2, gcd: 2}
```

## Description

Returns an object containing:
- x: reduced numerator
- y: reduced denominator
- gcd: greatest common divisor used for reduction
