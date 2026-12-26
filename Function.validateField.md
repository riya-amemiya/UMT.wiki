[umt](../wiki/globals) / validateField

# Function: validateField()

> **validateField**(`meta`, `value`): `string` \| `undefined`

Defined in: [Decorator/validateField.ts:9](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Decorator/validateField.ts#L9)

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
