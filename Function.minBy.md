[umt](../wiki/globals) / minBy

# Function: minBy()

> **minBy**\<`T`, `K`\>(`array`, `selector`): `T` \| `undefined`

Defined in: [Array/minBy.ts:10](https://github.com/riya-amemiya/UMT/blob/4c10b4bf4c36997963d6579b4408783a9127b5b9/package/main/src/Array/minBy.ts#L10)

Returns the element whose selected value is the smallest
Values are compared with `<`, so the first element wins ties and a key that
never compares as smaller (such as NaN) never replaces the current minimum.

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

The element with the smallest selected value, or undefined for an empty array

## Example

```ts
minBy([{ n: 2 }, { n: 1 }, { n: 1 }], (item) => item.n); // { n: 1 } (the second element)
```
