[umt](../wiki/globals) / first

# Function: first()

> **first**\<`T`\>(`array`): [`First`](../wiki/TypeAlias.First)\<`T`\> *extends* `never` ? `T`\[`number`\] \| `undefined` : [`First`](../wiki/TypeAlias.First)\<`T`\>

Defined in: [Array/first.ts:9](https://github.com/riya-amemiya/UMT/blob/d192f5e778066dfa5aab63eccc32f57b03c4d6c8/package/main/src/Array/first.ts#L9)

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
