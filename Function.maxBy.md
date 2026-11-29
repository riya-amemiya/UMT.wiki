[umt](../wiki/globals) / maxBy

# Function: maxBy()

> **maxBy**\<`T`, `K`\>(`array`, `selector`): `T` \| `undefined`

Defined in: [Array/maxBy.ts:10](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Array/maxBy.ts#L10)

Returns the element whose selected value is the largest
Values are compared with `>`, so the first element wins ties and a key that
never compares as larger (such as NaN) never replaces the current maximum.

## Type Parameters

### T

`T`

### K

`K`

## Parameters

### array

`T`[]

The array to scan

### selector

(`value`) => `K`

Function returning the value to compare

## Returns

`T` \| `undefined`

The element with the largest selected value, or undefined for an empty array

## Example

```ts
maxBy([{ n: 1 }, { n: 2 }, { n: 2 }], (item) => item.n); // { n: 2 } (the second element)
```
