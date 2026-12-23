[umt](../wiki/globals) / lazyZip

# Function: lazyZip()

> **lazyZip**\<`T`\>(...`iterables`): `Generator`\<`T`, `void`, `undefined`\>

Defined in: [Iterator/lazyZip.ts:10](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/Iterator/lazyZip.ts#L10)

Lazily combines values from several iterables at corresponding positions
Stops as soon as any iterable is exhausted and then closes every source iterator.

## Type Parameters

### T

`T` *extends* `unknown`[]

## Parameters

### iterables

...\{ \[K in string \| number \| symbol\]: Iterable\<T\[K\], any, any\> \}

The source iterables

## Returns

`Generator`\<`T`, `void`, `undefined`\>

A generator yielding one tuple per position

## Example

```ts
const pairs = lazyZip([1, 2, 3], ["a", "b"]);
[...pairs]; // [[1, "a"], [2, "b"]]
```
