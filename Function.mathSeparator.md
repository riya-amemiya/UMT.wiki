[umt](../wiki/globals) / mathSeparator

# Function: mathSeparator()

> **mathSeparator**(`input`): \[`number`, `number`\]

Defined in: [Math/mathSeparator.ts:14](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Math/mathSeparator.ts#L14)

Separates a number at its highest place value

## Parameters

### input

`string` \| `number`

Value to separate

## Returns

\[`number`, `number`\]

[number, number] [primary value (highest place), remainder]

## Example

```ts
mathSeparator(1250); // [1000, 250]
```

## Description

This function takes a number and separates it into two parts:
1. The highest place value (e.g., 1000 for 1250)
2. The remainder (e.g., 250 for 1250)
It also handles decimal numbers appropriately
