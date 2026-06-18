[umt](../wiki/globals) / arraysJoin

# Function: arraysJoin()

> **arraysJoin**\<`A`\>(`array`, ...`arrays`): `A`

Defined in: [Array/arraysJoin.ts:8](https://github.com/riya-amemiya/UMT/blob/57cf8ae0a9746b1dc15ce08952efdc377c86abd8/package/main/src/Array/arraysJoin.ts#L8)

Join arrays without duplicates

## Type Parameters

### A

`A` *extends* `unknown`[]

## Parameters

### array

`unknown`[]

First array to join

### arrays

...`unknown`[]

Additional arrays to join

## Returns

`A`

Array with unique elements from all input arrays

## Example

```ts
arraysJoin([1, 2, 3], [2, 3, 4]); // [1, 2, 3, 4]
```
