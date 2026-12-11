[umt](../wiki/globals) / parseJson

# Function: parseJson()

> **parseJson**\<`T`\>(`json`): `T`

Defined in: [Tool/parseJson.ts:16](https://github.com/riya-amemiya/UMT/blob/bbc06fb73080101b3035f21666a90fb1c67561a2/package/main/src/Tool/parseJson.ts#L16)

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
