[umt](../wiki/globals) / lazyFilter

# Function: lazyFilter()

> **lazyFilter**\<`T`\>(`iterable`, `predicate`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyFilter.ts:10](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Iterator/lazyFilter.ts#L10)

Lazily filters values from an iterable using a generator

## Type Parameters

### T

`T`

## Parameters

### iterable

`Iterable`\<`T`\>

The source iterable

### predicate

(`value`, `index`) => `boolean`

The filter predicate

## Returns

`Generator`\<`T`, `void`, `undefined`\>

A generator yielding filtered values

## Example

```ts
const evens = lazyFilter([1, 2, 3, 4], (n) => n % 2 === 0);
[...evens]; // [2, 4]
```
