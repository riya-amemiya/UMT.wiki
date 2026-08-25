[umt](../wiki/globals) / waitFor

# Function: waitFor()

> **waitFor**\<`T`\>(`condition`, `options?`): `Promise`\<`NonNullable`\<`T`\>\>

Defined in: [Async/waitFor.ts:21](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Async/waitFor.ts#L21)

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
