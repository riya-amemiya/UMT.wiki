[umt](../wiki/globals) / timeout

# Function: timeout()

> **timeout**\<`T`\>(`promise`, `ms`): `Promise`\<`T`\>

Defined in: [Async/timeout.ts:10](https://github.com/riya-amemiya/UMT/blob/6aa78bf7b3d7330021c33c4def64b51543828112/package/main/src/Async/timeout.ts#L10)

Wraps a promise with a timeout, rejecting if it does not
resolve within the specified milliseconds

## Type Parameters

### T

`T`

## Parameters

### promise

`Promise`\<`T`\>

The promise to wrap

### ms

`number`

The timeout in milliseconds

## Returns

`Promise`\<`T`\>

The result of the promise or a timeout error

## Example

```ts
const result = await timeout(fetch("/api"), 5000);
```
