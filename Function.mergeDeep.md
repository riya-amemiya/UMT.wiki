[umt](../wiki/globals) / mergeDeep

# Function: mergeDeep()

> **mergeDeep**\<`T`, `U`\>(`target`, ...`sources`): `T` & [`UnionToIntersection`](../wiki/TypeAlias.UnionToIntersection)\<`U`\[`number`\]\>

Defined in: [Object/mergeDeep.ts:39](https://github.com/riya-amemiya/UMT/blob/4ee74acd002409b7eafddddd8bbd0a4a6b772434/package/main/src/Object/mergeDeep.ts#L39)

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

The source objects to merge from. A source that is null or
undefined is skipped.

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
