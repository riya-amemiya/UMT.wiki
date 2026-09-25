[umt](../wiki/globals) / InferInputs

# Type Alias: InferInputs\<Inputs\>

> **InferInputs**\<`Inputs`\> = `Inputs` *extends* readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[] ? `{ [K in keyof Inputs]: FunctionExtractValidatedType<Inputs[K]> }` : `any`[]

Defined in: [Validate/function/core.ts:31](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/Validate/function/core.ts#L31)

## Type Parameters

### Inputs

`Inputs`
