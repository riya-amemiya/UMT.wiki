[umt](../wiki/globals) / getFieldMeta

# Function: getFieldMeta()

> **getFieldMeta**(`target`, `propertyKey`): [`FieldMeta`](../wiki/Interface.FieldMeta)

Defined in: [Decorator/getFieldMeta.ts:11](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Decorator/getFieldMeta.ts#L11)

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
