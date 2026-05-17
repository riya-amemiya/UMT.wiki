[umt](../wiki/globals) / instanceof\_

# Function: instanceof\_()

> **instanceof\_**\<`T`\>(`classConstructor`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T`, `T`\>

Defined in: [Validate/instanceof/core.ts:26](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Validate/instanceof/core.ts#L26)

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

`string`

Custom error message for validation failure

## Returns

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`T`, `T`\>

- Validator function for instances of the constructor
