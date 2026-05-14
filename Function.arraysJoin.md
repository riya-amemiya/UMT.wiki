[umt](../wiki/globals) / arraysJoin

# Function: arraysJoin()

> **arraysJoin**\<`A`\>(`array`, ...`arrays`): `A`

Defined in: [Array/arraysJoin.ts:8](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Array/arraysJoin.ts#L8)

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
