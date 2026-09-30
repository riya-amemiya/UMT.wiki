[umt](../wiki/globals) / InferInputs

# Type Alias: InferInputs\<Inputs\>

> **InferInputs**\<`Inputs`\> = `Inputs` *extends* readonly [`FunctionAnyValidator`](../wiki/TypeAlias.FunctionAnyValidator)[] ? `{ [K in keyof Inputs]: FunctionExtractValidatedType<Inputs[K]> }` : `any`[]

Defined in: [Validate/function/core.ts:31](https://github.com/riya-amemiya/UMT/blob/8fec9ebb9beec73a3c78055e6593ffb67b4cce46/package/main/src/Validate/function/core.ts#L31)

## Type Parameters

### Inputs

`Inputs`
