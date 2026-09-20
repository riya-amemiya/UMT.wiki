[umt](../wiki/globals) / sleep

# Function: sleep()

> **sleep**(`ms`): `Promise`\<`void`\>

Defined in: [Async/sleep.ts:8](https://github.com/riya-amemiya/UMT/blob/31aa620280fdf5ef575f659a1d2e6faa8d3cc914/package/main/src/Async/sleep.ts#L8)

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
