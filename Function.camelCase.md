[umt](../wiki/globals) / camelCase

# Function: camelCase()

> **camelCase**(`string_`): `string`

Defined in: [String/camelCase.ts:11](https://github.com/riya-amemiya/UMT/blob/36d3ceeaa57fdc61e4dc483db871e6f49fe6ce24/package/main/src/String/camelCase.ts#L11)

Converts a string to camelCase.
Characters other than ASCII letters and digits are separators, as in kebabCase:
they are dropped and the letter after them is capitalized.

## Parameters

### string\_

`string`

## Returns

`string`

The camelCase string

## Example

```ts
camelCase("hello-world"); // "helloWorld"
camelCase("a-ß"); // "a"
```
