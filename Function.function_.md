[umt](../wiki/globals) / function\_

# Function: function\_()

> **function\_**\<`S`\>(`schema?`, `message?`): [`FunctionValidator`](../wiki/Interface.FunctionValidator)\<`ExtractInput`\<`S`\>, `ExtractOutput`\<`S`\>\>

Defined in: [Validate/function/core.ts:90](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/function/core.ts#L90)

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

[`FunctionValidator`](../wiki/Interface.FunctionValidator)\<`ExtractInput`\<`S`\>, `ExtractOutput`\<`S`\>\>

- Validator augmented with `implement()`
