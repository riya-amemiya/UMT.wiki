[umt](../wiki/globals) / words

# Function: words()

> **words**(`string_`, `pattern?`): `string`[]

Defined in: [String/words.ts:15](https://github.com/riya-amemiya/UMT/blob/2a916a624edeb38da41102a19d4923a3be67bfad/package/main/src/String/words.ts#L15)

Splits a string into words on case boundaries and non-alphanumeric separators.
Uses Unicode property escapes so CJK and other letters are preserved.
Combining marks belong to the letter or number before them, so composed and
decomposed text (NFC and NFD) is split alike.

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
words("cafe\u0301Bar"); // ["cafe\u0301", "Bar"]
```
