[umt](../wiki/globals) / FunctionSchema

# Interface: FunctionSchema

Defined in: [Validate/function/core.ts:38](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/function/core.ts#L38)

Function schema definition. `input` describes positional parameters and
`output` describes the return type. Both are optional; when omitted the
validator only enforces that the value is callable.

## Properties

### input?

> `optional` **input?**: readonly `AnyValidator`[]

Defined in: [Validate/function/core.ts:39](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/function/core.ts#L39)

***

### output?

> `optional` **output?**: `AnyValidator`

Defined in: [Validate/function/core.ts:40](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/function/core.ts#L40)
