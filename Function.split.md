[umt](../wiki/globals) / split

# Function: split()

> **split**(`separator`, `limit?`): (`value`) => `string`[]

Defined in: [Pipe/split.ts:11](https://github.com/riya-amemiya/UMT/blob/c627a45427da8ad16be376734568dd60b1c502ca/package/main/src/Pipe/split.ts#L11)

Creates a pipe operator that splits a string into an array of substrings

## Parameters

### separator

`string` \| `RegExp`

The pattern describing where each split occurs

### limit?

`number`

The maximum number of substrings to return

## Returns

An operator that returns the substrings

(`value`) => `string`[]

## Example

```ts
pipe("a,b,c", split(",")); // ["a", "b", "c"]
pipe("a,b,c", split(",", 2)); // ["a", "b"]
```
