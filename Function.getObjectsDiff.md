[umt](../wiki/globals) / getObjectsDiff

# Function: getObjectsDiff()

> **getObjectsDiff**\<`T`\>(`object`, ...`objects`): `Partial`\<`T`\>

Defined in: [Object/getObjectsDiff.ts:37](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Object/getObjectsDiff.ts#L37)

Extract key-value pairs that appear in exactly one input object.

A key-value pair is considered "shared" if the same key with the same value (===)
exists in two or more objects. Only pairs unique to a single object are returned.
When all values for a key are plain objects, the function recurses to find
the diff subset. If the recursive result is empty, the key is excluded.
When multiple unique pairs share the same key (different values),
the last value wins. Symbol keys are ignored.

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

Object containing only key-value pairs unique to one input.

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
getObjectsDiff({ a: 1, b: 2 }, { b: 2, c: 3 });
// { a: 1, c: 3 }

getObjectsDiff({ a: { b: 1, c: 2 }, d: 3 }, { a: { b: 1, d: 4 }, d: 3 });
// { a: { c: 2, d: 4 } }
```
