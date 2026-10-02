[umt](../wiki/globals) / setOf

# Function: setOf()

> **setOf**\<`IV`, `T`\>(`itemValidator?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`Set`\<`T`\>, `Set`\<`T`\>\>

Defined in: [Validate/set/core.ts:33](https://github.com/riya-amemiya/UMT/blob/3ef32d37219802816ac5ead8f282445f3169337c/package/main/src/Validate/set/core.ts#L33)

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

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`Set`\<`T`\>, `Set`\<`T`\>\>

- Validator function for Set instances
