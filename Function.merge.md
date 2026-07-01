[umt](../wiki/globals) / merge

# Function: merge()

> **merge**\<`T`, `U`\>(`target`, ...`sources`): `T` & [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\[`number`\]\>

Defined in: [Object/merge.ts:19](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Object/merge.ts#L19)

Merges multiple objects into a single object (shallow merge)

## Type Parameters

### T

`T` *extends* `Record`\<`string`, `unknown`\>

### U

`U` *extends* `Record`\<`string`, `unknown`\>[]

## Parameters

### target

`T`

The target object to merge into

### sources

...`U`

The source objects to merge from

## Returns

`T` & [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\[`number`\]\>

The merged object

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)
