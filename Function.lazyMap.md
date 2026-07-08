[umt](../wiki/globals) / lazyMap

# Function: lazyMap()

> **lazyMap**\<`T`, `U`\>(`iterable`, `function_`): `Generator`\<`U`, `void`, `undefined`\>

Defined in: [Iterator/lazyMap.ts:10](https://github.com/riya-amemiya/UMT/blob/d2859020c364fb4c864914d645d0d7446bd96b48/package/main/src/Iterator/lazyMap.ts#L10)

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
