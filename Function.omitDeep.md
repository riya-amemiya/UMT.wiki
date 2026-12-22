[umt](../wiki/globals) / omitDeep

# Function: omitDeep()

> **omitDeep**\<`T`, `K`\>(`object`, ...`keys`): [`OmitDeep`](../wiki/TypeAlias.OmitDeep)\<`T`, `K`\>

Defined in: [Object/omitDeep.ts:41](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Object/omitDeep.ts#L41)

Creates a new object by deeply removing properties from the source object
based on specified keys. This is the counterpart of `pickDeep`.

Each key is removed with `unset`, so plain objects and arrays along a path are
shallow-copied and the source object is not mutated. Keys that do not exist
are ignored.

## Type Parameters

### T

`T` *extends* `object`

Type of the source object.

### K

`K` *extends* readonly [`PickDeepKey`](../wiki/TypeAlias.PickDeepKey)\<`T`\>[]

Type of property keys to remove. Must be a subset of PickDeepKey<T>.

## Parameters

### object

`T`

The source object to remove properties from.

### keys

...`K`

Property keys to remove. Can use dot notation for nested properties.

## Returns

[`OmitDeep`](../wiki/TypeAlias.OmitDeep)\<`T`, `K`\>

A new object without the specified properties.

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
Sanitize user-controlled keys before calling.

## Example

```typescript
const obj = { a: { b: { c: 1, d: 2 }, e: 3 }, f: 4 };
const omitted = omitDeep(obj, "a.b.c", "f");
// omitted will be { a: { b: { d: 2 }, e: 3 } }
```
