[umt](../wiki/globals) / subtract

# Function: subtract()

> **subtract**(...`numbers`): `number`

Defined in: [Math/subtract.ts:24](https://github.com/riya-amemiya/UMT/blob/d201eba5c46c36138d1b69b7289df84fd22e8806/package/main/src/Math/subtract.ts#L24)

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

Subtracts the decimal values of the numbers exactly and rounds the result once.
The first argument is the minuend, and all subsequent arguments are subtracted
from it.
