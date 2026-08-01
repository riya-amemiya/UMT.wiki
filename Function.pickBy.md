[umt](../wiki/globals) / pickBy

# Function: pickBy()

> **pickBy**\<`T`\>(`object`, `predicate`): `Partial`\<`T`\>

Defined in: [Object/pickBy.ts:11](https://github.com/riya-amemiya/UMT/blob/d3c359ad4882fe28fbfd77dd023794bb7a3f90bf/package/main/src/Object/pickBy.ts#L11)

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
