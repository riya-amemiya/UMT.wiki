[umt](../wiki/globals) / has

# Function: has()

> **has**\<`T`\>(`object`, `path`): `boolean`

Defined in: [Object/has.ts:22](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Object/has.ts#L22)

Determines if an object has a specified path

## Type Parameters

### T

`T` *extends* `object`

## Parameters

### object

`T`

Object to check

### path

`string` \| `string`[]

Path to check

## Returns

`boolean`

Returns true if path exists, false otherwise

## Example

```ts
has({ a: { b: 1 } }, "a.b"); // true
has({ a: { b: 1 } }, ["a", "b"]); // true
has({ a: { b: 1 } }, "a.c"); // false
```

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)
