[umt](../wiki/globals) / sleep

# Function: sleep()

> **sleep**(`ms`): `Promise`\<`void`\>

Defined in: [Async/sleep.ts:8](https://github.com/riya-amemiya/UMT/blob/9fd97def257a61ae244a6e1c885ed12a538e135e/package/main/src/Async/sleep.ts#L8)

Returns a promise that resolves after the specified milliseconds

## Parameters

### ms

`number`

The number of milliseconds to sleep

## Returns

`Promise`\<`void`\>

A promise that resolves after the delay

## Example

```ts
await sleep(1000);
```
