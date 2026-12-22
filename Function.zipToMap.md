[umt](../wiki/globals) / zipToMap

# Function: zipToMap()

> **zipToMap**\<`K`, `V`\>(`keys`, `values`): `Map`\<`K`, `V`\>

Defined in: [Map/zipToMap.ts:12](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Map/zipToMap.ts#L12)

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
