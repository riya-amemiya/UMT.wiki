[umt](../wiki/globals) / flattenObject

# Function: flattenObject()

> **flattenObject**\<`T`\>(`object`, `separator?`): `Record`\<`string`, `unknown`\>

Defined in: [Object/flattenObject.ts:13](https://github.com/riya-amemiya/UMT/blob/98c94577ded278a7d31379e1d80499b366b4a8e4/package/main/src/Object/flattenObject.ts#L13)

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
