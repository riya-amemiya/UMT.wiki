[umt](../wiki/globals) / getFieldMeta

# Function: getFieldMeta()

> **getFieldMeta**(`target`, `propertyKey`): [`FieldMeta`](../wiki/Interface.FieldMeta)

Defined in: [Decorator/getFieldMeta.ts:11](https://github.com/riya-amemiya/UMT/blob/257848bed72bfadd5689f16af6d20c7fa3cac148/package/main/src/Decorator/getFieldMeta.ts#L11)

Returns the metadata entry for a field, creating an empty one on first
access.

## Parameters

### target

`object`

The class prototype.

### propertyKey

`PropertyKey`

The field to look up.

## Returns

[`FieldMeta`](../wiki/Interface.FieldMeta)

The field's metadata entry.
