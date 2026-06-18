[umt](../wiki/globals) / matches

# Function: matches()

> **matches**(`pattern`): (`object`) => `boolean`

Defined in: [Predicate/matches.ts:12](https://github.com/riya-amemiya/UMT/blob/b9db4963576a0bd298997e026b04dffea7eb905a/package/main/src/Predicate/matches.ts#L12)

Creates a predicate that checks whether an object matches
all properties of the given pattern using strict equality

## Parameters

### pattern

`Record`\<`string`, `unknown`\>

The pattern to match against

## Returns

A predicate that tests objects

(`object`) => `boolean`

## Example

```ts
const isAdmin = matches({ role: "admin" });
isAdmin({ name: "Alice", role: "admin" }); // true
isAdmin({ name: "Bob", role: "user" }); // false
```
