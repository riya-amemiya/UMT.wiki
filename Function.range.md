[umt](../wiki/globals) / range

# Function: range()

> **range**(`start`, `end?`, `step?`): `number`[]

Defined in: [Array/range.ts:10](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Array/range.ts#L10)

Generates an array of sequential numbers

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
