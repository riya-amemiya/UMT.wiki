[umt](../wiki/globals) / toBaseN

# Function: toBaseN()

> **toBaseN**(`value`, `radix?`): `string`

Defined in: [Math/toBaseN.ts:10](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Math/toBaseN.ts#L10)

Converts a number to a string representation in the specified base

## Parameters

### value

`number`

The number to convert

### radix?

`number` = `2`

The base to convert to (2-36)

## Returns

`string`

String representation of the number in the specified base

## Examples

```ts
toBaseN(10); // "1010" (binary)
```

```ts
toBaseN(15, 16); // "f" (hexadecimal)
```

```ts
toBaseN(255, 16); // "ff" (hexadecimal)
```
