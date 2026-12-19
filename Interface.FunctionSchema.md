[umt](../wiki/globals) / FunctionSchema

# Interface: FunctionSchema

Defined in: [Validate/function/core.ts:46](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Validate/function/core.ts#L46)

Function schema definition. `input` describes positional parameters and
`output` describes the return type. Both are optional; when omitted the
validator only enforces that the value is callable.

## Properties

### input?

> `optional` **input?**: readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[]

Defined in: [Validate/function/core.ts:47](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Validate/function/core.ts#L47)

***

### output?

> `optional` **output?**: [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)

Defined in: [Validate/function/core.ts:48](https://github.com/riya-amemiya/UMT/blob/2d1a031cbc5910ebb40c752a6e9598de1a1e070f/package/main/src/Validate/function/core.ts#L48)
