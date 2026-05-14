[umt](../wiki/globals) / FunctionReturnType

# Interface: FunctionReturnType\<Inputs, Output\>

Defined in: [Validate/function/core.ts:66](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L66)

Validator return type. Carries the inferred function signature through
the `type` field so `SchemaToInterface` can recover it.

## Type Parameters

### Inputs

`Inputs`

Tuple of validators describing positional parameters

### Output

`Output`

Validator describing the return value

## Properties

### message

> **message**: `string`

Defined in: [Validate/function/core.ts:68](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L68)

***

### type

> **type**: [`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

Defined in: [Validate/function/core.ts:69](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L69)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/function/core.ts:67](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/function/core.ts#L67)
