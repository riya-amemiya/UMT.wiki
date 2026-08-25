[umt](../wiki/globals) / countOccurrences

# Function: countOccurrences()

> **countOccurrences**(`string_`, `search`): `number`

Defined in: [String/countOccurrences.ts:11](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/String/countOccurrences.ts#L11)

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
