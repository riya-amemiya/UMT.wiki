[umt](../wiki/globals) / FunctionSchema

# Interface: FunctionSchema

Defined in: [Validate/function/core.ts:42](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/function/core.ts#L42)

Function schema definition. `input` describes positional parameters and
`output` describes the return type. Both are optional; when omitted the
validator only enforces that the value is callable.

## Properties

### input?

> `optional` **input?**: readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[]

Defined in: [Validate/function/core.ts:43](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/function/core.ts#L43)

***

### output?

> `optional` **output?**: [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)

Defined in: [Validate/function/core.ts:44](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Validate/function/core.ts#L44)
