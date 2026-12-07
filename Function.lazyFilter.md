[umt](../wiki/globals) / lazyFilter

# Function: lazyFilter()

> **lazyFilter**\<`T`\>(`iterable`, `predicate`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyFilter.ts:10](https://github.com/riya-amemiya/UMT/blob/67f4408b8ee095bb98f79c1c44db73b1c823c196/package/main/src/Iterator/lazyFilter.ts#L10)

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
