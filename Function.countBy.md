[umt](../wiki/globals) / countBy

# Function: countBy()

> **countBy**\<`T`, `K`\>(`array`, `iteratee`): `Record`\<`K`, `number`\>

Defined in: [Array/countBy.ts:10](https://github.com/riya-amemiya/UMT/blob/bc2847a5aad08ba9722941817a02c5ade6f4ca9a/package/main/src/Array/countBy.ts#L10)

Counts elements of an array grouped by an iteratee key

## Type Parameters

### T

`T`

### K

`K` *extends* `string` \| `number`

## Parameters

### array

`T`[]

Array to count

### iteratee

(`value`, `index`, `array`) => `K`

Function to determine the group key for each element

## Returns

`Record`\<`K`, `number`\>

Object mapping keys to counts

## Examples

```ts
countBy([6.1, 4.2, 6.3], Math.floor); // { '4': 1, '6': 2 }
```

```ts
countBy(["one", "two", "three"], (s) => s.length); // { '3': 2, '5': 1 }
```
