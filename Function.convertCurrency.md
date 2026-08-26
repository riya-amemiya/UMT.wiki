[umt](../wiki/globals) / convertCurrency

# Function: convertCurrency()

> **convertCurrency**\<`T`\>(`inputString`, `conversionRates?`): `string`

Defined in: [Math/calculator/convertCurrency.ts:14](https://github.com/riya-amemiya/UMT/blob/5c9deca8589e6647c671a60edae3fc65f9604311/package/main/src/Math/calculator/convertCurrency.ts#L14)

Converts currency amounts in a string using currency symbols.

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### inputString

`string`

String containing a currency amount to convert

### conversionRates?

`T`

Object mapping currency symbols to conversion rates

## Returns

`string`

Converted currency amount as a string, or the original string if conversion is not possible

## Examples

```ts
convertCurrency("¥100", { "¥": 0.01 }); // "1"
```

```ts
convertCurrency("$50", { "$": 1.2 }); // "60"
```

```ts
convertCurrency("€200", { "€": 1.1 }); // "220"
```
