[umt](../wiki/globals) / countOccurrences

# Function: countOccurrences()

> **countOccurrences**(`string_`, `search`): `number`

Defined in: [String/countOccurrences.ts:11](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/String/countOccurrences.ts#L11)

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
