[umt](../wiki/globals) / omitBy

# Function: omitBy()

> **omitBy**\<`T`\>(`object`, `predicate`): `Partial`\<`T`\>

Defined in: [Object/omitBy.ts:11](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Object/omitBy.ts#L11)

Creates a new object containing only entries for which the predicate returns false.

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

Rejection predicate

## Returns

`Partial`\<`T`\>

A new object with the remaining entries

## Example

```ts
omitBy({ a: 1, b: undefined, c: 3 }, (v) => v === undefined); // { a: 1, c: 3 }
```
