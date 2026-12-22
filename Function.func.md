[umt](../wiki/globals) / func

# Function: func()

> **func**\<`S`\>(`schema?`, `message?`): [`FunctionValidator`](../wiki/Interface.FunctionValidator)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferFunction`](../wiki/TypeAlias.InferFunction)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\>, [`InferFunction`](../wiki/TypeAlias.InferFunction)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\>\>

Defined in: [Validate/function/core.ts:100](https://github.com/riya-amemiya/UMT/blob/6abc50d401e3b6f84e27364948b7e85491aee020/package/main/src/Validate/function/core.ts#L100)

Creates a function validator. When invoked the validator only checks that
the value is callable; use `.implement()` on the returned validator to
obtain a runtime-checked wrapper that asserts the schema for each call.

## Type Parameters

### S

`S` *extends* [`FunctionSchema`](../wiki/Interface.FunctionSchema) = [`FunctionSchema`](../wiki/Interface.FunctionSchema)

Function schema type, captured for input/output inference

## Parameters

### schema?

`S`

Function schema definition

### message?

`string`

Custom error message for type validation

## Returns

[`FunctionValidator`](../wiki/Interface.FunctionValidator)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\> & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<[`InferFunction`](../wiki/TypeAlias.InferFunction)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\>, [`InferFunction`](../wiki/TypeAlias.InferFunction)\<[`ExtractInput`](../wiki/TypeAlias.ExtractInput)\<`S`\>, [`ExtractOutput`](../wiki/TypeAlias.ExtractOutput)\<`S`\>\>\>

- Validator augmented with `implement()`
