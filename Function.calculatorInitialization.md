[umt](../wiki/globals) / calculatorInitialization

# Function: calculatorInitialization()

> **calculatorInitialization**\<`T`\>(`exchange`): (`x`) => `string`

Defined in: [Math/calculator/calculatorInitialization.ts:10](https://github.com/riya-amemiya/UMT/blob/fd6eb71770f4fac04ee5e76bd6616d578e0a53f5/package/main/src/Math/calculator/calculatorInitialization.ts#L10)

Initializes a calculator function with exchange rates

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### exchange

`T`

Exchange rates object

## Returns

- Configured calculator function

(`x`) => `string`

## Examples

```ts
calculatorInitialization({ $: 100 })("$1"); // "100"
```

```ts
calculatorInitialization({ EUR: 1.2 })("EUR5 + 10"); // "16"
```
