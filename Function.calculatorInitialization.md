[umt](../wiki/globals) / calculatorInitialization

# Function: calculatorInitialization()

> **calculatorInitialization**\<`T`\>(`exchange`): (`x`) => `string`

Defined in: [Math/calculator/calculatorInitialization.ts:10](https://github.com/riya-amemiya/UMT/blob/ea0876a68c4117e777efcd16c7c979a34b2a8e30/package/main/src/Math/calculator/calculatorInitialization.ts#L10)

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
