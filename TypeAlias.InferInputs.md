[umt](../wiki/globals) / InferInputs

# Type Alias: InferInputs\<Inputs\>

> **InferInputs**\<`Inputs`\> = `Inputs` *extends* readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[] ? `{ [K in keyof Inputs]: FunctionExtractValidatedType<Inputs[K]> }` : `any`[]

Defined in: [Validate/function/core.ts:27](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L27)

## Type Parameters

### Inputs

`Inputs`
