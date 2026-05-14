[umt](../wiki/globals) / instanceof\_

# Function: instanceof\_()

> **instanceof\_**\<`T`\>(`classConstructor`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>

Defined in: [Validate/instanceof/core.ts:22](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/instanceof/core.ts#L22)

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

- Validator function for instances of the constructor

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>
