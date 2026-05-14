[umt](../wiki/globals) / FunctionValidator

# Interface: FunctionValidator()\<Inputs, Output\>

Defined in: [Validate/function/core.ts:78](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L78)

Validator value enriched with an `implement()` method that returns a
runtime-checked wrapper of a concrete function matching the schema.

## Type Parameters

### Inputs

`Inputs`

Tuple of validators describing positional parameters

### Output

`Output`

Validator describing the return value

> **FunctionValidator**(`value`): [`FunctionReturnType`](../wiki/Interface.FunctionReturnType)\<`Inputs`, `Output`\>

Defined in: [Validate/function/core.ts:79](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L79)

Validator value enriched with an `implement()` method that returns a
runtime-checked wrapper of a concrete function matching the schema.

## Parameters

### value

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

## Returns

[`FunctionReturnType`](../wiki/Interface.FunctionReturnType)\<`Inputs`, `Output`\>

## Properties

### implement

> **implement**: (`function__`) => [`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

Defined in: [Validate/function/core.ts:80](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L80)

#### Parameters

##### function\_\_

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

#### Returns

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>
