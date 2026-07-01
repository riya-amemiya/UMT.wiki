[umt](../wiki/globals) / subtract

# Function: subtract()

> **subtract**(...`numbers`): `number`

Defined in: [Math/subtract.ts:19](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Math/subtract.ts#L19)

Performs subtraction with arbitrary number of arguments without floating point errors

## Parameters

### numbers

...`number`[]

Array of numbers to subtract

## Returns

`number`

The result of the subtraction

## Examples

```ts
subtract(0.1, 0.2); // -0.1
```

```ts
subtract(1, 0.1, 0.2); // 0.7
```

## Description

This function handles floating point precision issues by scaling the numbers
to integers before performing subtraction, then scaling back to the original
decimal places. The first argument is the minuend, and all subsequent arguments
are subtracted from it.
