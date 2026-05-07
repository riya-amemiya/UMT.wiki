[umt](../wiki/globals) / sleep

# Function: sleep()

> **sleep**(`ms`): `Promise`\<`void`\>

Defined in: [Async/sleep.ts:8](https://github.com/riya-amemiya/UMT/blob/c3647caa8434cf83f7679e81e83af0acd822f136/package/main/src/Async/sleep.ts#L8)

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
