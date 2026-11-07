[umt](../wiki/globals) / countOccurrences

# Function: countOccurrences()

> **countOccurrences**(`string_`, `search`): `number`

Defined in: [String/countOccurrences.ts:11](https://github.com/riya-amemiya/UMT/blob/82ddca37cdb414a012c30f28c7b94672a7262ffc/package/main/src/String/countOccurrences.ts#L11)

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
