[umt](../wiki/globals) / FunctionValidator

# Interface: FunctionValidator()\<Inputs, Output\>

Defined in: [Validate/function/core.ts:82](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/function/core.ts#L82)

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

Defined in: [Validate/function/core.ts:83](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/function/core.ts#L83)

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

Defined in: [Validate/function/core.ts:84](https://github.com/riya-amemiya/UMT/blob/d172fe68207ab5408da850e2e28691d25d1df603/package/main/src/Validate/function/core.ts#L84)

#### Parameters

##### function\_\_

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

#### Returns

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>
