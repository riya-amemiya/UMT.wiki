[umt](../wiki/globals) / FunctionValidator

# Interface: FunctionValidator()\<Inputs, Output\>

Defined in: [Validate/function/core.ts:74](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/function/core.ts#L74)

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

Defined in: [Validate/function/core.ts:75](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/function/core.ts#L75)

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

Defined in: [Validate/function/core.ts:76](https://github.com/riya-amemiya/UMT/blob/21b10ee2835c9221a877bd4df7f93a8a14e33fd3/package/main/src/Validate/function/core.ts#L76)

#### Parameters

##### function\_\_

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>

#### Returns

[`InferFunction`](../wiki/TypeAlias.InferFunction)\<`Inputs`, `Output`\>
