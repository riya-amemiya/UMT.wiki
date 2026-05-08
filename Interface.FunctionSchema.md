[umt](../wiki/globals) / FunctionSchema

# Interface: FunctionSchema

Defined in: [Validate/function/core.ts:38](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/function/core.ts#L38)

Function schema definition. `input` describes positional parameters and
`output` describes the return type. Both are optional; when omitted the
validator only enforces that the value is callable.

## Properties

### input?

> `optional` **input?**: readonly `AnyValidator`[]

Defined in: [Validate/function/core.ts:39](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/function/core.ts#L39)

***

### output?

> `optional` **output?**: `AnyValidator`

Defined in: [Validate/function/core.ts:40](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/Validate/function/core.ts#L40)
