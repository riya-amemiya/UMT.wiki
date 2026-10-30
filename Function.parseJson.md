[umt](../wiki/globals) / parseJson

# Function: parseJson()

> **parseJson**\<`T`\>(`json`): `T`

Defined in: [Tool/parseJson.ts:16](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Tool/parseJson.ts#L16)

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
