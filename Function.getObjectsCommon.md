[umt](../wiki/globals) / getObjectsCommon

# Function: getObjectsCommon()

> **getObjectsCommon**\<`T`\>(`object`, ...`objects`): `Partial`\<`T`\>

Defined in: [Object/getObjectsCommon.ts:37](https://github.com/riya-amemiya/UMT/blob/12f66a66ea662a2ae6f6898829e02103b5bd3223/package/main/src/Object/getObjectsCommon.ts#L37)

Extract key-value pairs common to all input objects.

A key-value pair is considered common when the key exists in every object
and the value is strictly equal (===) across all objects.
When all values for a key are plain objects, the function recurses to find
the common subset. If the recursive result is empty, the key is excluded.
Symbol keys are ignored.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

Type of the input objects.

## Parameters

### object

`T`

The first object.

### objects

...`Record`\<`string`, `unknown`\>[]

Additional objects to compare.

## Returns

`Partial`\<`T`\>

Object containing only the key-value pairs shared by all inputs.

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)

## Example

```typescript
getObjectsCommon({ a: 1, b: 2 }, { a: 1, c: 3 });
// { a: 1 }

getObjectsCommon({ a: { b: 1, c: 2 }, d: 3 }, { a: { b: 1, d: 4 }, d: 3 });
// { a: { b: 1 }, d: 3 }
```
