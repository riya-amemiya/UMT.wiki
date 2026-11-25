[umt](../wiki/globals) / trim

# Function: trim()

> **trim**(): (`value`) => `string`

Defined in: [Pipe/trim.ts:9](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/Pipe/trim.ts#L9)

Creates a pipe operator that removes leading and trailing whitespace from a string

## Returns

An operator that returns the trimmed string

(`value`) => `string`

## Example

```ts
pipe("  hello  ", trim()); // "hello"
```
