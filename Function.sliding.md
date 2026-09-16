[umt](../wiki/globals) / sliding

# Function: sliding()

> **sliding**\<`T`\>(`array`, `size`, `step?`): `T`[][]

Defined in: [Array/sliding.ts:10](https://github.com/riya-amemiya/UMT/blob/d2cf6a6e95e20415361d38524d17f725e5b997ca/package/main/src/Array/sliding.ts#L10)

Returns overlapping windows of a fixed size from an array

## Type Parameters

### T

`T`

## Parameters

### array

`T`[]

The array to window

### size

`number`

Window size

### step?

`number` = `1`

Step between window starts

## Returns

`T`[][]

Array of windows (incomplete trailing windows are omitted)

## Examples

```ts
sliding([1, 2, 3, 4, 5], 3); // [[1, 2, 3], [2, 3, 4], [3, 4, 5]]
```

```ts
sliding([1, 2, 3, 4, 5], 3, 2); // [[1, 2, 3], [3, 4, 5]]
```
