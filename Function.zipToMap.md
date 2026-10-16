[umt](../wiki/globals) / zipToMap

# Function: zipToMap()

> **zipToMap**\<`K`, `V`\>(`keys`, `values`): `Map`\<`K`, `V`\>

Defined in: [Map/zipToMap.ts:12](https://github.com/riya-amemiya/UMT/blob/21e80b3080a2ed4c89a3ee49b78c408644a9f74e/package/main/src/Map/zipToMap.ts#L12)

Creates a Map from two arrays, using the first as keys and the second as values.
Pairs are formed at corresponding positions; iteration stops at the shorter
length, matching the behavior of zip. Duplicate keys keep the latest value.

## Type Parameters

### K

`K`

### V

`V`

## Parameters

### keys

`K`[]

Array of keys

### values

`V`[]

Array of values

## Returns

`Map`\<`K`, `V`\>

Map pairing keys with values at the same index

## Example

```ts
zipToMap(["a", "b"], [1, 2]); // Map { "a" => 1, "b" => 2 }
zipToMap(["a", "b", "c"], [1, 2]); // Map { "a" => 1, "b" => 2 }
```
