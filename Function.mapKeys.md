[umt](../wiki/globals) / mapKeys

# Function: mapKeys()

> **mapKeys**\<`T`\>(`object`, `function_`): `Record`\<`string`, `T`\[keyof `T`\]\>

Defined in: [Object/mapKeys.ts:25](https://github.com/riya-amemiya/UMT/blob/31aa620280fdf5ef575f659a1d2e6faa8d3cc914/package/main/src/Object/mapKeys.ts#L25)

Creates an object with the same values as the given object, but
with keys transformed by the provided function.

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

## Parameters

### object

`T`

The source object.

### function\_

(`value`, `key`) => `string`

The function invoked per key. Receives (value, key).

## Returns

`Record`\<`string`, `T`\[keyof `T`\]\>

A new object with transformed keys.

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
mapKeys({ a: 1, b: 2 }, (_value, key) => key.toUpperCase());
// { A: 1, B: 2 }
```
