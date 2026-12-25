[umt](../wiki/globals) / flatMap

# Function: flatMap()

> **flatMap**\<`T`, `U`\>(`function_`): (`array`) => `U`[]

Defined in: [Pipe/flatMap.ts:9](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Pipe/flatMap.ts#L9)

Creates a pipe operator that maps each array element and flattens the result by one level

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### function\_

(`value`, `index`) => `U` \| readonly `U`[]

The function that returns a value or an array for each element

## Returns

An operator that returns the flattened array

(`array`) => `U`[]

## Example

```ts
pipe([1, 2], flatMap((x) => [x, x * 10])); // [1, 10, 2, 20]
```
