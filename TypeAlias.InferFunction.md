[umt](../wiki/globals) / InferFunction

# Type Alias: InferFunction\<Inputs, Output\>

> **InferFunction**\<`Inputs`, `Output`\> = (...`arguments_`) => [`InferOutput`](../wiki/TypeAlias.InferOutput)\<`Output`\>

Defined in: [Validate/function/core.ts:60](https://github.com/riya-amemiya/UMT/blob/51f2f1be91e99b03d1ae85d613756a5847e7fafb/package/main/src/Validate/function/core.ts#L60)

Inferred function signature from a `FunctionSchema`. Used by callers via
`SchemaToInterface` and as the return type of `implement()`.

## Type Parameters

### Inputs

`Inputs`

Tuple of validators describing positional parameters

### Output

`Output`

Validator describing the return value

## Parameters

### arguments\_

...[`InferInputs`](../wiki/TypeAlias.InferInputs)\<`Inputs`\>

## Returns

[`InferOutput`](../wiki/TypeAlias.InferOutput)\<`Output`\>
