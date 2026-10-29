[umt](../wiki/globals) / file

# Function: file()

> **file**(`message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`File`, `File`\>

Defined in: [Validate/file/core.ts:22](https://github.com/riya-amemiya/UMT/blob/cb8f66cd65eec3e907d2e1df26a79a76ed9c5e5b/package/main/src/Validate/file/core.ts#L22)

Creates a validator that checks whether a value is a `File` (or `Blob` in
runtimes where `File` is not available)

## Parameters

### message?

`string` = `""`

Custom error message for type validation

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`File`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`File`, `File`\>

- Validator function for File / Blob instances
