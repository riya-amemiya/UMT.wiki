[umt](../wiki/globals) / set\_

# Function: set\_()

> **set\_**\<`IV`, `T`\>(`itemValidator?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\>

Defined in: [Validate/set/core.ts:28](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/set/core.ts#L28)

Creates a Set validator. When a per-element validator is supplied, every
element of the set must satisfy it; iteration short-circuits at the first
failure and surfaces the failing message.

## Type Parameters

### IV

`IV` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>

Validator for set elements

### T

`T` = [`SetExtractValidatedType`](../wiki/TypeAlias.SetExtractValidatedType)\<`IV`\>

## Parameters

### itemValidator?

`IV`

Validator applied to every element

### message?

`string`

Custom error message for type validation

## Returns

- Validator function for Set instances

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\>
