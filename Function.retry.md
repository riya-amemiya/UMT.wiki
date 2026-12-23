[umt](../wiki/globals) / retry

# Function: retry()

> **retry**\<`T`\>(`function_`, `options?`): `Promise`\<`T`\>

Defined in: [Async/retry.ts:47](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/Async/retry.ts#L47)

Retries an async function until it succeeds or the retry budget is exhausted.
Supports fixed, linear, or exponential backoff, optional jitter, an optional
`maxDelay` upper bound applied to each computed delay after jitter, and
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

## Examples

```ts
await retry(() => fetch("/api"), { retries: 5, backoff: "exponential", jitter: true });
```

```ts
await retry(() => fetch("/api"), { delay: 500, backoff: "exponential", maxDelay: 5000 });
```
