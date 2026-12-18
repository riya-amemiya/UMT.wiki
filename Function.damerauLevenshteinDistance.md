[umt](../wiki/globals) / damerauLevenshteinDistance

# Function: damerauLevenshteinDistance()

> **damerauLevenshteinDistance**(`string1`, `string2`): `number`

Defined in: [String/damerauLevenshteinDistance.ts:15](https://github.com/riya-amemiya/UMT/blob/c627a45427da8ad16be376734568dd60b1c502ca/package/main/src/String/damerauLevenshteinDistance.ts#L15)

Calculates the optimal string alignment (restricted Damerau-Levenshtein) distance
between two strings. Insertions, deletions, substitutions and transpositions of
two adjacent characters each count as one edit, and no substring is edited twice.
Characters are compared as UTF-16 code units, like levenshteinDistance.
Uses three rows sized by the shorter string, so space is O(min(N, M)).

## Parameters

### string1

`string`

First string to compare

### string2

`string`

Second string to compare

## Returns

`number`

The optimal string alignment distance

## Example

```ts
damerauLevenshteinDistance("ca", "ac"); // 1
damerauLevenshteinDistance("kitten", "sitting"); // 3
damerauLevenshteinDistance("ca", "abc"); // 3
```
