[umt](../wiki/globals) / keyBy

# Function: keyBy()

> **keyBy**\<`T`\>(`collection`, `iteratee?`): `Record`\<`PropertyName`, `T`\>

Defined in: [Object/keyBy.ts:20](https://github.com/riya-amemiya/UMT/blob/47269c6ca3ed1bd79671aaa8d7210bbbde2d4b22/package/main/src/Object/keyBy.ts#L20)

Creates an object composed of keys generated from the results of running each element of collection through iteratee

## Type Parameters

### T

`T`

## Parameters

### collection

`Record`\<`PropertyName`, `T`\> \| `T`[]

The collection to iterate over

### iteratee?

`Iteratee`\<`T`\>

The iteratee function or property name to generate the key

## Returns

`Record`\<`PropertyName`, `T`\>

## Remarks

**Prototype pollution warning:** This function does not filter out
prototype-polluting keys (`__proto__`, `constructor`, `prototype`).
If processing user-controlled input, sanitize with the appropriate
`removePrototype*` helper before calling this function:
- `removePrototype` — shallow sanitization of a single object
- `removePrototypeDeep` — recursive sanitization of a single object (for deeply nested data)
- `removePrototypeMap` — shallow sanitization of an array of objects
- `removePrototypeMapDeep` — recursive sanitization of an array of objects (for deeply nested data)
