[umt](../wiki/globals) / uuid

# Function: uuid()

> **uuid**(`versions?`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/uuid.ts:20](https://github.com/riya-amemiya/UMT/blob/ea892470a83295d002587c5903d11fb4e5eddbcb/package/main/src/Validate/string/uuid.ts#L20)

Creates a validator for checking if a string is a valid UUID

## Parameters

### versions?

`number`[] = `...`

Array of supported UUID versions (1-7)

### message?

`string`

Custom error message for validation failure

## Returns

[`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

- Validator for UUID strings
