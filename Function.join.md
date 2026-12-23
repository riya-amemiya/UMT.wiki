[umt](../wiki/globals) / join

# Function: join()

> **join**(`separator?`): (`array`) => `string`

Defined in: [Pipe/join.ts:10](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Pipe/join.ts#L10)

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
