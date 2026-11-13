[umt](../wiki/globals) / arraysJoin

# Function: arraysJoin()

> **arraysJoin**\<`A`\>(`array`, ...`arrays`): `A`

Defined in: [Array/arraysJoin.ts:10](https://github.com/riya-amemiya/UMT/blob/5a488e8a789a2158af86bc5d93cbf0d91798653f/package/main/src/Array/arraysJoin.ts#L10)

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
