[umt](../wiki/globals) / file

# Function: file()

> **file**(`message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`File`, `File`\>

Defined in: [Validate/file/core.ts:18](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/Validate/file/core.ts#L18)

Creates a validator that checks whether a value is a `File` or any other
`Blob`. Every value is rejected in runtimes without `Blob`.

## Parameters

### message?

`string` = `""`

Custom error message for type validation

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`File`, `File`\>

- Validator function for File / Blob instances
