[umt](../wiki/globals) / mathSeparator

# Function: mathSeparator()

> **mathSeparator**(`input`): \[`number`, `number`\]

Defined in: [Math/mathSeparator.ts:14](https://github.com/riya-amemiya/UMT/blob/de39a421c1f71feb187af685b9f2e12baa82d3ac/package/main/src/Math/mathSeparator.ts#L14)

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
