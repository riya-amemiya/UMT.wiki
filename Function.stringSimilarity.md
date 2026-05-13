[umt](../wiki/globals) / stringSimilarity

# Function: stringSimilarity()

> **stringSimilarity**(`string1`, `string2`): `number`

Defined in: [String/stringSimilarity.ts:10](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/String/stringSimilarity.ts#L10)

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
