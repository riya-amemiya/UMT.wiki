[umt](../wiki/globals) / sentenceCase

# Function: sentenceCase()

> **sentenceCase**(`string_`): `string`

Defined in: [String/sentenceCase.ts:15](https://github.com/riya-amemiya/UMT/blob/9e8b6838542f4852278faff0b6b881cfca56a5a0/package/main/src/String/sentenceCase.ts#L15)

Converts a string to Sentence case: the first word capitalized,
every other word lower case, all separated by single spaces.
Words are split with words.

## Parameters

### string\_

`string`

Input string

## Returns

`string`

Sentence case string

## Example

```ts
sentenceCase("helloWorld foo-bar"); // "Hello world foo bar"
sentenceCase("XMLHttpRequest"); // "Xml http request"
sentenceCase(""); // ""
```
