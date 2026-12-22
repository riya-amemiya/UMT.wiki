[umt](../wiki/globals) / pickDeep

# Function: pickDeep()

> **pickDeep**\<`T`, `K`\>(`object`, ...`keys`): [`PickDeep`](../wiki/TypeAlias.PickDeep)\<`T`, `K`\>

Defined in: [Object/pickDeep.ts:37](https://github.com/riya-amemiya/UMT/blob/a985209b9f4c455166ed560610280ddb47822cfb/package/main/src/Object/pickDeep.ts#L37)

Creates a new object by deeply selecting properties from the source object based on specified keys.

## Type Parameters

### T

`T` *extends* `object`

Type of the source object.

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]

Type of property keys to select. Must be a subset of PickDeepKey<T>.

## Parameters

### object

`T`

The source object to extract properties from.

### keys

...`K`

Property keys to extract. Can use dot notation for nested properties.

## Returns

[`PickDeep`](../wiki/TypeAlias.PickDeep)\<`T`, `K`\>

A new object containing only the specified properties.

## Remarks

Only own properties are read and written. A key stops at the first segment
that is not an own property of the source.

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`). They never
change a prototype here, but the result has them as own properties when the
source does.
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)

## Example

```typescript
const obj = { a: { b: { c: 1, d: 2 }, e: 3 }, f: 4 };
const picked = pickDeep(obj, 'a.b.c', 'f');
// picked will be { a: { b: { c: 1 } }, f: 4 }
```
