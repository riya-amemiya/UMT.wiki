[umt](../wiki/globals) / defer

# Function: defer()

> **defer**\<`T`\>(): [`Deferred`](../wiki/Interface.Deferred)\<`T`\>

Defined in: [Async/defer.ts:19](https://github.com/riya-amemiya/UMT/blob/e78a77e666ff7db4c0a1a0ab5f9d5b192050f484/package/main/src/Async/defer.ts#L19)

Creates a deferred promise whose resolve and reject can be
called externally

## Type Parameters

### T

`T`

## Returns

[`Deferred`](../wiki/Interface.Deferred)\<`T`\>

An object with promise, resolve, and reject

## Example

```ts
const d = defer<number>();
d.resolve(42);
const value = await d.promise;
```
