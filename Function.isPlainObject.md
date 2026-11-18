[umt](../wiki/globals) / isPlainObject

# Function: isPlainObject()

> **isPlainObject**(`value`): `value is Record<string, unknown>`

Defined in: [Object/isPlainObject.ts:16](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Object/isPlainObject.ts#L16)

Checks if a value is a plain object (created by Object constructor
or with a null prototype).

## Parameters

### value

`unknown`

The value to check.

## Returns

`value is Record<string, unknown>`

True if the value is a plain object, false otherwise.

## Example

```typescript
isPlainObject({});          // true
isPlainObject({ a: 1 });    // true
isPlainObject(new Map());   // false
isPlainObject(null);        // false
```
