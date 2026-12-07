[umt](../wiki/globals) / omitBy

# Function: omitBy()

> **omitBy**\<`T`\>(`object`, `predicate`): `Partial`\<`T`\>

Defined in: [Object/omitBy.ts:11](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Object/omitBy.ts#L11)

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
