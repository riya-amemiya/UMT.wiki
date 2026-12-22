[umt](../wiki/globals) / find

# Function: find()

> **find**\<`T`\>(`predicate`): (`array`) => `T` \| `undefined`

Defined in: [Pipe/find.ts:10](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Pipe/find.ts#L10)

Creates a pipe operator that returns the first array element matching a predicate

## Type Parameters

### T

`T`

## Parameters

### predicate

(`value`, `index`) => `boolean`

The condition the element must satisfy

## Returns

An operator that returns the first match, or undefined

(`array`) => `T` \| `undefined`

## Example

```ts
pipe([1, 2, 3], find((x) => x > 1)); // 2
pipe([1, 2, 3], find((x) => x > 5)); // undefined
```
