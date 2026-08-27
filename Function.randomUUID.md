[umt](../wiki/globals) / randomUUID

# Function: randomUUID()

> **randomUUID**(): `string`

Defined in: [Random/randomUuid.ts:23](https://github.com/riya-amemiya/UMT/blob/c361bda42fc03cdff1e804ad7855acbdf2f12989/package/main/src/Random/randomUuid.ts#L23)

Generates a UUID v4 string. Uses `crypto.randomUUID` when available,
otherwise falls back to `crypto.getRandomValues`.

## Returns

`string`

A UUID v4 in canonical 8-4-4-4-12 hex form

## Example

```ts
randomUUID(); // e.g. "1b9d6bcd-bbfd-4b2d-9b5d-ab8dfbbd4bed"
```
