[umt](../wiki/globals) / set\_

# Function: set\_()

> **set\_**\<`IV`, `T`\>(`itemValidator?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Set`\<`T`\>\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`Set`\<`T`\>, `Set`\<`T`\>\>

Defined in: [Validate/set/core.ts:32](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Validate/set/core.ts#L32)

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
