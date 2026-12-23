[umt](../wiki/globals) / gcd

# Function: gcd()

> **gcd**(`x`, `y`, ...`z`): `number`

Defined in: [Math/gcd.ts:34](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Math/gcd.ts#L34)

Greatest Common Divisor (GCD)

## Parameters

### x

`number`

First number

### y

`number`

Second number

### z

...`number`[]

Additional numbers (optional)

## Returns

`number`

number The GCD of all input numbers, or NaN when the GCD of non-zero
numbers involves NaN or Infinity

## Examples

```ts
gcd(12, 18); // 6
```

```ts
gcd(0, 0.5, 0.75); // 0.25
```
