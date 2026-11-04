[umt](../wiki/globals) / valueSwap

# Function: valueSwap()

> **valueSwap**(`x`, `y`): \[`number`, `number`\]

Defined in: [Math/valueSwap.ts:9](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Math/valueSwap.ts#L9)

Swaps two numbers to ensure x < y

## Parameters

### x

`number`

First number

### y

`number`

Second number

## Returns

\[`number`, `number`\]

Array with numbers in ascending order

## Examples

```ts
valueSwap(2, 1); // [1, 2]
```

```ts
valueSwap(1, 2); // [1, 2]
```
