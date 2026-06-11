[umt](../wiki/globals) / valueSwap

# Function: valueSwap()

> **valueSwap**(`x`, `y`): \[`number`, `number`\]

Defined in: [Math/valueSwap.ts:9](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/Math/valueSwap.ts#L9)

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
