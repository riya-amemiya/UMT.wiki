[umt](../wiki/globals) / ensurePrefix

# Function: ensurePrefix()

> **ensurePrefix**(`string_`, `prefix`): `string`

Defined in: [String/ensurePrefix.ts:11](https://github.com/riya-amemiya/UMT/blob/2f97d2910a2484836a0fb7a399ca740049acca24/package/main/src/String/ensurePrefix.ts#L11)

Ensures a string starts with the given prefix, prepending it only when it
is not already present.

## Parameters

### string\_

`string`

Input string

### prefix

`string`

Prefix to ensure

## Returns

`string`

String guaranteed to start with the prefix

## Example

```ts
ensurePrefix("example.com", "https://"); // "https://example.com"
ensurePrefix("https://example.com", "https://"); // "https://example.com"
```
