[umt](../wiki/globals) / filter

# Function: filter()

> **filter**\<`T`\>(`predicate`): (`array`) => `T`[]

Defined in: [Pipe/filter.ts:9](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Pipe/filter.ts#L9)

Creates a pipe operator that keeps the array elements matching a predicate

## Type Parameters

### T

`T`

## Parameters

### predicate

(`value`, `index`) => `boolean`

The condition each element must satisfy

## Returns

An operator that returns the matching elements

(`array`) => `T`[]

## Example

```ts
pipe([1, 2, 3, 4], filter((x) => x % 2 === 0)); // [2, 4]
```
