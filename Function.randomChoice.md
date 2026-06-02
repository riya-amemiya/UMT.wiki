[umt](../wiki/globals) / randomChoice

# Function: randomChoice()

> **randomChoice**\<`T`\>(`items`): `T`

Defined in: [Random/randomChoice.ts:9](https://github.com/riya-amemiya/UMT/blob/8686c5a1a53d988070334ac68f22bc5344cc437e/package/main/src/Random/randomChoice.ts#L9)

Returns a uniformly random element from the input array.

## Type Parameters

### T

`T`

Element type

## Parameters

### items

readonly `T`[]

Source array (must be non-empty)

## Returns

`T`

A randomly selected element

## Example

```ts
randomChoice(["a", "b", "c"]);
```
