[umt](../wiki/globals) / FunctionReturnType

# Interface: FunctionReturnType\<Inputs, Output\>

Defined in: [Validate/function/core.ts:70](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/function/core.ts#L70)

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

Defined in: [Validate/function/core.ts:72](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/function/core.ts#L72)

***

### type

> **type**: [`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

Defined in: [Validate/function/core.ts:73](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/function/core.ts#L73)

***

### validate

> **validate**: `boolean`

Defined in: [Validate/function/core.ts:71](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Validate/function/core.ts#L71)
