[umt](../wiki/globals) / lazyFilter

# Function: lazyFilter()

> **lazyFilter**\<`T`\>(`iterable`, `predicate`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyFilter.ts:10](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/Iterator/lazyFilter.ts#L10)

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
