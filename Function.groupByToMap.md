[umt](../wiki/globals) / groupByToMap

# Function: groupByToMap()

> **groupByToMap**\<`T`, `K`\>(`array`, `iteratee`): `Map`\<`K`, `T`[]\>

Defined in: [Map/groupByToMap.ts:12](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Map/groupByToMap.ts#L12)

Groups elements of an array into a Map based on a given iteratee function.
Unlike groupBy which returns Record<K, T[]>, this preserves insertion order
and allows any key type (including objects and symbols).

## Type Parameters

### T

`T`

### K

`K`

## Parameters

### array

`T`[]

Array to group

### iteratee

(`value`, `index`, `array`) => `K`

Function to determine the group key for each element

## Returns

`Map`\<`K`, `T`[]\>

Map with grouped elements keyed by the iteratee result

## Example

```ts
groupByToMap([6.1, 4.2, 6.3], Math.floor); // Map { 6 => [6.1, 6.3], 4 => [4.2] }
groupByToMap(["one", "two", "three"], (str) => str.length); // Map { 3 => ['one', 'two'], 5 => ['three'] }
```
