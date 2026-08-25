[umt](../wiki/globals) / validateField

# Function: validateField()

> **validateField**(`meta`, `value`): `string` \| `undefined`

Defined in: [Decorator/validateField.ts:9](https://github.com/riya-amemiya/UMT/blob/67a45ea18622428b9f304a5e4f1ca78d8ab34786/package/main/src/Decorator/validateField.ts#L9)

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
