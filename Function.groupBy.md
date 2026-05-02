[umt](../wiki/globals) / groupBy

# Function: groupBy()

> **groupBy**\<`T`, `K`\>(`array`, `iteratee`): `Record`\<`K`, `T`[]\>

Defined in: [Array/groupBy.ts:11](https://github.com/riya-amemiya/UMT/blob/1e3b7ccc3e61eab28cca07c6791367f9292cb982/package/main/src/Array/groupBy.ts#L11)

Groups elements of an array based on a given iteratee function

## Type Parameters

### T

`T`

### K

`K` *extends* `string` \| `number`

## Parameters

### array

`T`[]

Array to group

### iteratee

(`value`, `index`, `array`) => `K`

Function to determine the group key for each element

## Returns

`Record`\<`K`, `T`[]\>

Object with grouped elements

## Example

```ts
groupBy([6.1, 4.2, 6.3], Math.floor); // { '4': [4.2], '6': [6.1, 6.3] }
groupBy(["one", "two", "three"], (str) => str.length); // { '3': ['one', 'two'], '5': ['three'] }
groupBy(["apple", "banana", "carrot"], (str) => str[0]); // { 'a': ['apple'], 'b': ['banana'], 'c': ['carrot'] }
```
