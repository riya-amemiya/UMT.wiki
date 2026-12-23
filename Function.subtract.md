[umt](../wiki/globals) / subtract

# Function: subtract()

> **subtract**(...`numbers`): `number`

Defined in: [Math/subtract.ts:25](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Math/subtract.ts#L25)

Performs subtraction with arbitrary number of arguments without floating point errors

## Parameters

### numbers

...`number`[]

Array of numbers to subtract

## Returns

`number`

The result of the subtraction

## Throws

If there are no arguments

## Examples

```ts
subtract(0.1, 0.2); // -0.1
```

```ts
subtract(1, 0.1, 0.2); // 0.7
```

## Description

Subtracts the decimal values of the numbers exactly and rounds the result once.
The first argument is the minuend, and all subsequent arguments are subtracted
from it.
