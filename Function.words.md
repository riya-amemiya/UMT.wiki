[umt](../wiki/globals) / words

# Function: words()

> **words**(`string_`, `pattern?`): `string`[]

Defined in: [String/words.ts:12](https://github.com/riya-amemiya/UMT/blob/6dc546f9d6342d233c103ece23d3feec302f46c0/package/main/src/String/words.ts#L12)

Splits a string into words on case boundaries and non-alphanumeric separators.
Uses Unicode property escapes so CJK and other letters are preserved.

## Parameters

### string\_

`string`

Input string

### pattern?

`RegExp`

Custom matching pattern; defaults to a Unicode word matcher

## Returns

`string`[]

Array of words

## Example

```ts
words("helloWorld foo-bar"); // ["hello", "World", "foo", "bar"]
words("XMLHttpRequest"); // ["XML", "Http", "Request"]
```
