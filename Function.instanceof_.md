[umt](../wiki/globals) / instanceof\_

# Function: instanceof\_()

> **instanceof\_**\<`T`\>(`classConstructor`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>

Defined in: [Validate/instanceof/core.ts:22](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/instanceof/core.ts#L22)

Creates a validator that checks whether a value is an instance of the given
constructor. Subclasses of the constructor satisfy the validator, matching
native `instanceof` semantics.

## Type Parameters

### T

`T`

The instance type produced by the constructor

## Parameters

### classConstructor

`Constructor`\<`T`\>

Constructor whose instances are accepted

### message?

`string`

Custom error message for validation failure

## Returns

- Validator function for instances of the constructor

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`T`\>
