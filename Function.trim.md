[umt](../wiki/globals) / trim

# Function: trim()

> **trim**(): (`value`) => `string`

Defined in: [Pipe/trim.ts:9](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Pipe/trim.ts#L9)

Creates a pipe operator that removes leading and trailing whitespace from a string

## Returns

An operator that returns the trimmed string

(`value`) => `string`

## Example

```ts
pipe("  hello  ", trim()); // "hello"
```
