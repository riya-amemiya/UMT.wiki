[umt](../wiki/globals) / validateField

# Function: validateField()

> **validateField**(`meta`, `value`): `string` \| `undefined`

Defined in: [Decorator/validateField.ts:9](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Decorator/validateField.ts#L9)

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
