[umt](../wiki/globals) / InferInputs

# Type Alias: InferInputs\<Inputs\>

> **InferInputs**\<`Inputs`\> = `Inputs` *extends* readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[] ? `{ [K in keyof Inputs]: FunctionExtractValidatedType<Inputs[K]> }` : `any`[]

Defined in: [Validate/function/core.ts:31](https://github.com/riya-amemiya/UMT/blob/6dc546f9d6342d233c103ece23d3feec302f46c0/package/main/src/Validate/function/core.ts#L31)

## Type Parameters

### Inputs

`Inputs`
