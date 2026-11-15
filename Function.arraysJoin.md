[umt](../wiki/globals) / arraysJoin

# Function: arraysJoin()

> **arraysJoin**\<`A`\>(`array`, ...`arrays`): `A`

Defined in: [Array/arraysJoin.ts:10](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/Array/arraysJoin.ts#L10)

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
