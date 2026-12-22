[umt](../wiki/globals) / gcd

# Function: gcd()

> **gcd**(`x`, `y`, ...`z`): `number`

Defined in: [Math/gcd.ts:16](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Math/gcd.ts#L16)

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

## Example

```ts
gcd(12, 18); // 6
```
