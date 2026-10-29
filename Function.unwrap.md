[umt](../wiki/globals) / unwrap

# Function: unwrap()

> **unwrap**\<`T`\>(`value`, `message`): `T`

Defined in: [Tool/unwrap.ts:9](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Tool/unwrap.ts#L9)

Unwraps a value that may be undefined or null, throwing an error if the value is absent

## Type Parameters

### T

`T`

The type of the value to unwrap

## Parameters

### value

`T` \| `null` \| `undefined`

The value to unwrap (may be undefined or null)

### message

`string`

The error message to throw if the value is absent

## Returns

`T`

The unwrapped value of type T

## Throws

If the value is undefined or null
