[umt](../wiki/globals) / unwrap

# Function: unwrap()

> **unwrap**\<`T`\>(`value`, `message`): `T`

Defined in: [Tool/unwrap.ts:9](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Tool/unwrap.ts#L9)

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
