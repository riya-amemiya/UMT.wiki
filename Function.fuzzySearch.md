[umt](../wiki/globals) / fuzzySearch

# Function: fuzzySearch()

> **fuzzySearch**(`query`, `items`, `threshold?`): `object`[]

Defined in: [String/fuzzySearch.ts:13](https://github.com/riya-amemiya/UMT/blob/7c7b3100557e9951715a9653b22d7cdb5b835f23/package/main/src/String/fuzzySearch.ts#L13)

Perform fuzzy string matching on an array of strings

## Parameters

### query

`string`

The search query

### items

`string`[]

Array of strings to search in

### threshold?

`number` = `0.6`

Similarity threshold (0-1) for matching (default: 0.6)

## Returns

`object`[]

Array of matching items with their similarity scores, sorted by best match

## Example

```ts
fuzzySearch("hello", ["hello", "world", "helo", "help"]);
// [{ item: "hello", score: 1 }, { item: "helo", score: 0.8 }, { item: "help", score: 0.6 }]
```
