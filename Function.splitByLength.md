[umt](../wiki/globals) / splitByLength

# Function: splitByLength()

> **splitByLength**(`string_`, `length`): `string`[]

Defined in: [String/splitByLength.ts:10](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/String/splitByLength.ts#L10)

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
