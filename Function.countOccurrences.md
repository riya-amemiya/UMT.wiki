[umt](../wiki/globals) / countOccurrences

# Function: countOccurrences()

> **countOccurrences**(`string_`, `search`): `number`

Defined in: [String/countOccurrences.ts:11](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/String/countOccurrences.ts#L11)

Counts the number of non-overlapping occurrences of a substring within a
string. Returns 0 when the search string is empty.

## Parameters

### string\_

`string`

Input string

### search

`string`

Substring to count

## Returns

`number`

Number of occurrences

## Example

```ts
countOccurrences("ababab", "ab"); // 3
countOccurrences("aaaa", "aa"); // 2
```
