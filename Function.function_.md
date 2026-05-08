[umt](../wiki/globals) / function\_

# Function: function\_()

> **function\_**\<`S`\>(`schema?`, `message?`): [`FunctionValidator`](../wiki/Interface.FunctionValidator)\<`ExtractInput`\<`S`\>, `ExtractOutput`\<`S`\>\>

Defined in: [Validate/function/core.ts:90](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/function/core.ts#L90)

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
