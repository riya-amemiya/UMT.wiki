[umt](../wiki/globals) / trim

# Function: trim()

> **trim**(): (`value`) => `string`

Defined in: [Pipe/trim.ts:9](https://github.com/riya-amemiya/UMT/blob/9e8b6838542f4852278faff0b6b881cfca56a5a0/package/main/src/Pipe/trim.ts#L9)

Creates a pipe operator that removes leading and trailing whitespace from a string

## Returns

An operator that returns the trimmed string

(`value`) => `string`

## Example

```ts
pipe("  hello  ", trim()); // "hello"
```
