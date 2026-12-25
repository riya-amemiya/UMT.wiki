[umt](../wiki/globals) / replace

# Function: replace()

> **replace**(`pattern`, `replacement`): (`value`) => `string`

Defined in: [Pipe/replace.ts:11](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Pipe/replace.ts#L11)

Creates a pipe operator that replaces matches of a pattern in a string

## Parameters

### pattern

`string` \| `RegExp`

The string or regular expression to search for

### replacement

`string`

The string that replaces each match

## Returns

An operator that returns the replaced string

(`value`) => `string`

## Example

```ts
pipe("a-b-c", replace("-", "+")); // "a+b-c"
pipe("a-b-c", replace(/-/g, "+")); // "a+b+c"
```
