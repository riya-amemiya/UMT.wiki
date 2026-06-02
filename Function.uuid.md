[umt](../wiki/globals) / uuid

# Function: uuid()

> **uuid**(`versions?`, `message?`): [`ValidateReturnType`](../wiki/Interface.ValidateReturnType)\<`string`\>

Defined in: [Validate/string/uuid.ts:20](https://github.com/riya-amemiya/UMT/blob/684ca88f8d24e169f1e360c24a3c3e9734b6d88f/package/main/src/Validate/string/uuid.ts#L20)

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
