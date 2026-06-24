[umt](../wiki/globals) / parseJson

# Function: parseJson()

> **parseJson**\<`T`\>(`json`): `T`

Defined in: [Tool/parseJson.ts:16](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Tool/parseJson.ts#L16)

Parses a JSON string into a typed JavaScript value

## Type Parameters

### T

`T` = `unknown`

The expected type of the parsed value (defaults to unknown)

## Parameters

### json

`string`

JSON string to parse

## Returns

`T`

Parsed value of type T

## Throws

If the JSON string is invalid
