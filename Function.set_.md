[umt](../wiki/globals) / set\_

# Function: set\_()

> **set\_**\<`IV`, `T`\>(`itemValidator?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\>

Defined in: [Validate/set/core.ts:26](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/set/core.ts#L26)

Creates a Set validator. When a per-element validator is supplied, every
element of the set must satisfy it; iteration short-circuits at the first
failure and surfaces the failing message.

## Type Parameters

### IV

`IV` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>

Validator for set elements

### T

`T` = `ExtractValidatedType`\<`IV`\>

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
