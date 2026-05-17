[umt](../wiki/globals) / calculatorInitialization

# Function: calculatorInitialization()

> **calculatorInitialization**\<`T`\>(`exchange`): (`x`) => `string`

Defined in: [Math/calculator/calculatorInitialization.ts:10](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Math/calculator/calculatorInitialization.ts#L10)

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
