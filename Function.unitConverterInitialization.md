[umt](../wiki/globals) / unitConverterInitialization

# Function: unitConverterInitialization()

> **unitConverterInitialization**\<`T`, `K`\>(`toBaseUnitRatios`): (`value`, `from`, `to`) => `number`

Defined in: [Unit/unitConverterInitialization.ts:20](https://github.com/riya-amemiya/UMT/blob/d2cf6a6e95e20415361d38524d17f725e5b997ca/package/main/src/Unit/unitConverterInitialization.ts#L20)

Unit converter initialization function
Creates a converter function that can convert between different units using base unit ratios

## Type Parameters

### T

`T` *extends* \{ \[k in string \| number \| symbol\]: number \}

Object type containing unit to base unit ratios

### K

`K` *extends* `string` \| `number` \| `symbol`

Key type of the ratios object (string, number, or symbol)

## Parameters

### toBaseUnitRatios

`T`

Object containing conversion ratios to the base unit

## Returns

A function that converts values between units

(`value`, `from`, `to`) => `number`

## Example

```ts
const lengthConverter = unitConverterInitialization({
  meters: 1,      // base unit
  kilometers: 1000,
  centimeters: 0.01
});
lengthConverter(5, "kilometers", "meters"); // returns 5000
```
