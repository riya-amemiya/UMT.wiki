[umt](../wiki/globals) / first

# Function: first()

> **first**\<`T`\>(`array`): [`First`](../wiki/TypeAlias.First)\<`T`\> *extends* `never` ? `T`\[`number`\] \| `undefined` : [`First`](../wiki/TypeAlias.First)\<`T`\>

Defined in: [Array/first.ts:9](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Array/first.ts#L9)

Returns the first element of an array

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### array

`T`

The input array

## Returns

[`First`](../wiki/TypeAlias.First)\<`T`\> *extends* `never` ? `T`\[`number`\] \| `undefined` : [`First`](../wiki/TypeAlias.First)\<`T`\>

The first element of the array, or undefined if the array is empty

## Example

```ts
first([1, 2, 3]); // 1
```
