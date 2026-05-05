[umt](../wiki/globals) / convertCurrency

# Function: convertCurrency()

> **convertCurrency**\<`T`\>(`inputString`, `conversionRates?`): `string`

Defined in: [Math/calculator/convertCurrency.ts:14](https://github.com/riya-amemiya/UMT/blob/32d7a302f70218409a45b4e07eb17b8729670c17/package/main/src/Math/calculator/convertCurrency.ts#L14)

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
