[umt](../wiki/globals) / randomUUID

# Function: randomUUID()

> **randomUUID**(): `string`

Defined in: [Random/randomUuid.ts:23](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Random/randomUuid.ts#L23)

Generates a UUID v4 string. Uses `crypto.randomUUID` when available,
otherwise falls back to `crypto.getRandomValues`.

## Returns

`string`

A UUID v4 in canonical 8-4-4-4-12 hex form

## Example

```ts
randomUUID(); // e.g. "1b9d6bcd-bbfd-4b2d-9b5d-ab8dfbbd4bed"
```
