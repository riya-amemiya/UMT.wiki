[umt](../wiki/globals) / waitFor

# Function: waitFor()

> **waitFor**\<`T`\>(`condition`, `options?`): `Promise`\<`NonNullable`\<`T`\>\>

Defined in: [Async/waitFor.ts:21](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Async/waitFor.ts#L21)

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
