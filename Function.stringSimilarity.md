[umt](../wiki/globals) / stringSimilarity

# Function: stringSimilarity()

> **stringSimilarity**(`string1`, `string2`): `number`

Defined in: [String/stringSimilarity.ts:10](https://github.com/riya-amemiya/UMT/blob/894d54b9491f96056d956f3afef2c454fd407e06/package/main/src/String/stringSimilarity.ts#L10)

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
