[umt](../wiki/globals) / file

# Function: file()

> **file**(`message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\>

Defined in: [Validate/file/core.ts:18](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/file/core.ts#L18)

Creates a validator that checks whether a value is a `File` (or `Blob` in
runtimes where `File` is not available)

## Parameters

### message?

`string`

Custom error message for type validation

## Returns

- Validator function for File / Blob instances

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\>
