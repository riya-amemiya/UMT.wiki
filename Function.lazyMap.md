[umt](../wiki/globals) / lazyMap

# Function: lazyMap()

> **lazyMap**\<`T`, `U`\>(`iterable`, `function_`): `Generator`\<`U`, `void`, `undefined`\>

Defined in: [Iterator/lazyMap.ts:10](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Iterator/lazyMap.ts#L10)

Lazily maps values from an iterable using a generator

## Type Parameters

### T

`T`

### U

`U`

## Parameters

### iterable

`Iterable`\<`T`\>

The source iterable

### function\_

(`value`, `index`) => `U`

The mapping function

## Returns

`Generator`\<`U`, `void`, `undefined`\>

A generator yielding mapped values

## Example

```ts
const doubled = lazyMap([1, 2, 3], (n) => n * 2);
[...doubled]; // [2, 4, 6]
```
