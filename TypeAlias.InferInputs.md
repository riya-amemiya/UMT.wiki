[umt](../wiki/globals) / InferInputs

# Type Alias: InferInputs\<Inputs\>

> **InferInputs**\<`Inputs`\> = `Inputs` *extends* readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[] ? `{ [K in keyof Inputs]: FunctionExtractValidatedType<Inputs[K]> }` : `any`[]

Defined in: [Validate/function/core.ts:31](https://github.com/riya-amemiya/UMT/blob/a733931a5b4b6346dbf7f0d688ee4d1d8a254bcf/package/main/src/Validate/function/core.ts#L31)

## Type Parameters

### Inputs

`Inputs`
