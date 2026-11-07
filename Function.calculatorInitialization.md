[umt](../wiki/globals) / calculatorInitialization

# Function: calculatorInitialization()

> **calculatorInitialization**\<`T`\>(`exchange`): (`x`) => `string`

Defined in: [Math/calculator/calculatorInitialization.ts:10](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/Math/calculator/calculatorInitialization.ts#L10)

Initializes a calculator function with exchange rates

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `string` \| `number`\>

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
