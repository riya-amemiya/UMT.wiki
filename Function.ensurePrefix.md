[umt](../wiki/globals) / ensurePrefix

# Function: ensurePrefix()

> **ensurePrefix**(`string_`, `prefix`): `string`

Defined in: [String/ensurePrefix.ts:11](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/String/ensurePrefix.ts#L11)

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
