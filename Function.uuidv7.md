[umt](../wiki/globals) / uuidv7

# Function: uuidv7()

> **uuidv7**(): `string`

Defined in: [Math/uuidv7.ts:18](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Math/uuidv7.ts#L18)

Generates a UUID v7 (Universally Unique Identifier version 7)

## Returns

`string`

A UUID v7 string in the format xxxxxxxx-xxxx-7xxx-8xxx-xxxxxxxxxxxx

## Example

```ts
const id = uuidv7(); // e.g. "018d6e78-e1e5-7c3c-8bf9-ae5942f2ba1c"
```

## Description

UUID v7 is time-ordered and contains:
- 48 bits of Unix timestamp in milliseconds
- 74 bits of random data
- 4 bits of version (7)
- 2 bits of variant (2)
This implementation follows the UUID v7 draft specification.
