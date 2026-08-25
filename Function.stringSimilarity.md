[umt](../wiki/globals) / stringSimilarity

# Function: stringSimilarity()

> **stringSimilarity**(`string1`, `string2`): `number`

Defined in: [String/stringSimilarity.ts:10](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/String/stringSimilarity.ts#L10)

Calculates the similarity between two strings as a percentage
Uses Levenshtein distance normalized by the length of the longer string

## Parameters

### string1

`string`

### string2

`string`

## Returns

`number`

Similarity score between 0 (completely different) and 1 (identical)
