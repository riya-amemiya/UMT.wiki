[umt](../wiki/globals) / range

# Function: range()

> **range**(`start`, `end?`, `step?`): `number`[]

Defined in: [Array/range.ts:18](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Array/range.ts#L18)

Generates an array of sequential numbers
Each value is start + index * step, calculated with the decimal values of the
arguments and rounded once.

## Parameters

### start

`number`

Starting number

### end?

`number`

Ending number (if omitted, generates array from 0 to start)

### step?

`number` = `1`

Step value (defaults to 1)

## Returns

`number`[]

Array of sequential numbers

## Examples

```ts
range(5); // [0, 1, 2, 3, 4]
```

```ts
range(2, 10, 2); // [2, 4, 6, 8]
```

```ts
range(0, 0.5, 0.1); // [0, 0.1, 0.2, 0.3, 0.4]
```
