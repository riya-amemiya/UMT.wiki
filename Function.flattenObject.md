[umt](../wiki/globals) / flattenObject

# Function: flattenObject()

> **flattenObject**\<`T`\>(`object`, `separator?`): `Record`\<`string`, `unknown`\>

Defined in: [Object/flattenObject.ts:13](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Object/flattenObject.ts#L13)

Recursively flattens a nested plain object into a single-level object
keyed by joined paths. Arrays and non-plain objects are kept as-is.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### object

`T`

Source nested object

### separator?

`string` = `"."`

Separator used to join path segments

## Returns

`Record`\<`string`, `unknown`\>

A flat object

## Example

```ts
flattenObject({ a: { b: { c: 1 } }, d: 2 }); // { "a.b.c": 1, d: 2 }
```
