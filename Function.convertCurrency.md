[umt](../wiki/globals) / convertCurrency

# Function: convertCurrency()

> **convertCurrency**\<`T`\>(`inputString`, `conversionRates?`): `string`

Defined in: [Math/calculator/convertCurrency.ts:14](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Math/calculator/convertCurrency.ts#L14)

Converts currency amounts in a string using currency symbols.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `string` \| `number`\>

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
