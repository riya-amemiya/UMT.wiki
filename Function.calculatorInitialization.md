[umt](../wiki/globals) / calculatorInitialization

# Function: calculatorInitialization()

> **calculatorInitialization**\<`T`\>(`exchange`): (`x`) => `string`

Defined in: [Math/calculator/calculatorInitialization.ts:10](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Math/calculator/calculatorInitialization.ts#L10)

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
