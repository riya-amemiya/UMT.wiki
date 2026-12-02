[umt](../wiki/globals) / Pipeline

# Interface: Pipeline()\<T\>

Defined in: [Tool/createPipeline.ts:7](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Tool/createPipeline.ts#L7)

Interface representing a pipeline.
When called without arguments, returns the stored value.
When called with a function argument, applies the function and generates a new Pipeline instance.

## Type Parameters

### T

`T`

The type of value being processed in the pipeline

## Call Signature

> **Pipeline**(): `T`

Defined in: [Tool/createPipeline.ts:8](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Tool/createPipeline.ts#L8)

Interface representing a pipeline.
When called without arguments, returns the stored value.
When called with a function argument, applies the function and generates a new Pipeline instance.

### Returns

`T`

## Call Signature

> **Pipeline**\<`U`\>(`transformer`): `Pipeline`\<`U`\>

Defined in: [Tool/createPipeline.ts:9](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Tool/createPipeline.ts#L9)

Interface representing a pipeline.
When called without arguments, returns the stored value.
When called with a function argument, applies the function and generates a new Pipeline instance.

### Type Parameters

#### U

`U`

### Parameters

#### transformer

(`input`) => `U`

### Returns

`Pipeline`\<`U`\>
