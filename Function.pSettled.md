[umt](../wiki/globals) / pSettled

# Function: pSettled()

> **pSettled**\<`T`\>(`tasks`, `limit?`): `Promise`\<[`SettledResult`](../wiki/TypeAlias.SettledResult)\<`T`\>[]\>

Defined in: [Async/pSettled.ts:15](https://github.com/riya-amemiya/UMT/blob/c627a45427da8ad16be376734568dd60b1c502ca/package/main/src/Async/pSettled.ts#L15)

Awaits all promises and returns their settled results, with an optional
concurrency limit applied during execution.

## Type Parameters

### T

`T`

Resolved value type

## Parameters

### tasks

`Iterable`\<`Promise`\<`T`\> \| (() => `Promise`\<`T`\>)\>

Promises or thunks

### limit?

`number`

Maximum concurrent in-flight tasks; unlimited when omitted

## Returns

`Promise`\<[`SettledResult`](../wiki/TypeAlias.SettledResult)\<`T`\>[]\>

Settled results in input order

## Example

```ts
await pSettled([Promise.resolve(1), Promise.reject(new Error("x"))]);
```
