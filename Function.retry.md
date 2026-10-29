[umt](../wiki/globals) / retry

# Function: retry()

> **retry**\<`T`\>(`function_`, `options?`): `Promise`\<`T`\>

Defined in: [Async/retry.ts:43](https://github.com/riya-amemiya/UMT/blob/e800ac69e81c59957e3c5bbf109d85bcb4a11544/package/main/src/Async/retry.ts#L43)

Retries an async function until it succeeds or the retry budget is exhausted.
Supports fixed, linear, or exponential backoff, optional jitter, and
AbortSignal cancellation.

## Type Parameters

### T

`T`

Return type of the function

## Parameters

### function\_

() => `Promise`\<`T`\>

The async function to invoke

### options?

[`RetryOptions`](../wiki/Interface.RetryOptions) = `{}`

Retry configuration

## Returns

`Promise`\<`T`\>

Result of the first successful invocation

## Example

```ts
await retry(() => fetch("/api"), { retries: 5, backoff: "exponential", jitter: true });
```
