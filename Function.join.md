[umt](../wiki/globals) / join

# Function: join()

> **join**(`separator?`): (`array`) => `string`

Defined in: [Pipe/join.ts:10](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Pipe/join.ts#L10)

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
