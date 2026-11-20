[umt](../wiki/globals) / deepClone

# Function: deepClone()

> **deepClone**\<`T`\>(`value`): `T`

Defined in: [Object/deepClone.ts:74](https://github.com/riya-amemiya/UMT/blob/25d9329dd97e2cedd62215cddeb98f25806c1313/package/main/src/Object/deepClone.ts#L74)

Creates a deep clone of the given value.

## Type Parameters

### T

`T`

## Parameters

### value

`T`

The value to deep clone.

## Returns

`T`

A deep clone of the input value.

## Example

```typescript
const original = { a: 1, b: { c: 2 } };
const cloned = deepClone(original);
cloned.b.c = 99;
original.b.c; // still 2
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
