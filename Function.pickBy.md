[umt](../wiki/globals) / pickBy

# Function: pickBy()

> **pickBy**\<`T`\>(`object`, `predicate`): `Partial`\<`T`\>

Defined in: [Object/pickBy.ts:11](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Object/pickBy.ts#L11)

Creates a new object containing only entries for which the predicate returns true.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

Type of the source object

## Parameters

### object

`T`

Source object

### predicate

(`value`, `key`) => `boolean`

Selector predicate

## Returns

`Partial`\<`T`\>

A new object with the filtered entries

## Example

```ts
pickBy({ a: 1, b: 2, c: 3 }, (v) => v > 1); // { b: 2, c: 3 }
```
