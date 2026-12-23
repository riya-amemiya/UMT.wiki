[umt](../wiki/globals) / join

# Function: join()

> **join**(`separator?`): (`array`) => `string`

Defined in: [Pipe/join.ts:10](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Pipe/join.ts#L10)

Creates a pipe operator that joins array elements into a string

## Parameters

### separator?

`string`

The string placed between elements, "," when omitted

## Returns

An operator that returns the joined string

(`array`) => `string`

## Example

```ts
pipe(["a", "b", "c"], join("-")); // "a-b-c"
pipe(["a", "b", "c"], join()); // "a,b,c"
```
