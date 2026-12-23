[umt](../wiki/globals) / camelCase

# Function: camelCase()

> **camelCase**(`string_`): `string`

Defined in: [String/camelCase.ts:11](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/String/camelCase.ts#L11)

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
