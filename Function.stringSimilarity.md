[umt](../wiki/globals) / stringSimilarity

# Function: stringSimilarity()

> **stringSimilarity**(`string1`, `string2`): `number`

Defined in: [String/stringSimilarity.ts:10](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/String/stringSimilarity.ts#L10)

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
