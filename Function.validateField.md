[umt](../wiki/globals) / validateField

# Function: validateField()

> **validateField**(`meta`, `value`): `string` \| `undefined`

Defined in: [Decorator/validateField.ts:9](https://github.com/riya-amemiya/UMT/blob/f37f69c2b5026fb6cc43b1ea1670ddb45cba59b1/package/main/src/Decorator/validateField.ts#L9)

Validates a single value against field metadata.

## Parameters

### meta

[`FieldMeta`](../wiki/Interface.FieldMeta)

The field metadata.

### value

`unknown`

The current field value.

## Returns

`string` \| `undefined`

The failure message, or undefined when the value is valid.
