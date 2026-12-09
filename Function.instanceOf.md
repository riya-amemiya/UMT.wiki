[umt](../wiki/globals) / instanceOf

# Function: instanceOf()

> **instanceOf**\<`T`\>(`classConstructor`, `message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T`, `T`\>

Defined in: [Validate/instanceof/core.ts:26](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Validate/instanceof/core.ts#L26)

Creates a validator that checks whether a value is an instance of the given
constructor. Subclasses of the constructor satisfy the validator, matching
native `instanceof` semantics.

## Type Parameters

### T

`T`

The instance type produced by the constructor

## Parameters

### classConstructor

[`Constructor`](../wiki/TypeAlias.Constructor)\<`T`\>

Constructor whose instances are accepted

### message?

`string` = `""`

Custom error message for validation failure

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T`, `T`\>

- Validator function for instances of the constructor
