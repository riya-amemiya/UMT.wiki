[umt](../wiki/globals) / mergeDeep

# Function: mergeDeep()

> **mergeDeep**\<`T`, `U`\>(`target`, ...`sources`): `T` & [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\[`number`\]\>

Defined in: [Object/mergeDeep.ts:62](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/Object/mergeDeep.ts#L62)

Deeply merges multiple objects into a single object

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

The deeply merged object

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)
