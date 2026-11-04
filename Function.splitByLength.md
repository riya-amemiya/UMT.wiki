[umt](../wiki/globals) / splitByLength

# Function: splitByLength()

> **splitByLength**(`string_`, `length`): `string`[]

Defined in: [String/splitByLength.ts:10](https://github.com/riya-amemiya/UMT/blob/b28d35480d3ac8e3e5904292999b8db056b366de/package/main/src/String/splitByLength.ts#L10)

Splits a string into chunks of the specified length. Surrogate-pair safe,
so characters outside the Basic Multilingual Plane are not split.

## Parameters

### string\_

`string`

Input string

### length

`number`

Maximum length of each chunk

## Returns

`string`[]

Array of string chunks

## Example

```ts
splitByLength("abcdefg", 3); // ["abc", "def", "g"]
```
