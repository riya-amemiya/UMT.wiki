[umt](../wiki/globals) / waitFor

# Function: waitFor()

> **waitFor**\<`T`\>(`condition`, `options?`): `Promise`\<`NonNullable`\<`T`\>\>

Defined in: [Async/waitFor.ts:21](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Async/waitFor.ts#L21)

Repeatedly evaluates a condition until it returns a truthy value or the
timeout elapses. Resolves with the final truthy value.

## Type Parameters

### T

`T`

Truthy result type

## Parameters

### condition

() => `T` \| `Promise`\<`T`\>

Condition predicate

### options?

[`WaitForOptions`](../wiki/Interface.WaitForOptions) = `{}`

Polling configuration

## Returns

`Promise`\<`NonNullable`\<`T`\>\>

The first truthy value

## Throws

When the timeout elapses or the signal aborts

## Example

```ts
await waitFor(() => document.querySelector("#root"), { interval: 100 });
```
