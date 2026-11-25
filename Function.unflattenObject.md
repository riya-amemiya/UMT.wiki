[umt](../wiki/globals) / unflattenObject

# Function: unflattenObject()

> **unflattenObject**(`flat`, `separator?`): `Record`\<`string`, `unknown`\>

Defined in: [Object/unflattenObject.ts:17](https://github.com/riya-amemiya/UMT/blob/8a1470d567fdc1ee5defe93cb083b52fdce907df/package/main/src/Object/unflattenObject.ts#L17)

Reconstructs a nested object from a flat path-keyed object.

## Parameters

### flat

`Record`\<`string`, `unknown`\>

Flat input keyed by joined paths

### separator?

`string` = `"."`

Separator used in path keys

## Returns

`Record`\<`string`, `unknown`\>

A nested object

## Remarks

**Prototype pollution warning:** Internally uses `set`, which does not
filter out prototype-polluting keys. Sanitize user-controlled keys.

## Example

```ts
unflattenObject({ "a.b.c": 1, d: 2 }); // { a: { b: { c: 1 } }, d: 2 }
```
