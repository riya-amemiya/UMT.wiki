[umt](../wiki/globals) / join

# Function: join()

> **join**(`separator?`): (`array`) => `string`

Defined in: [Pipe/join.ts:10](https://github.com/riya-amemiya/UMT/blob/be7c210153e438719fc00317882b868a426e7e86/package/main/src/Pipe/join.ts#L10)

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
