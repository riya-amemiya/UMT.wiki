[umt](../wiki/globals) / Pipeline

# Interface: Pipeline()\<T\>

Defined in: [Tool/createPipeline.ts:7](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/Tool/createPipeline.ts#L7)

Interface representing a pipeline.
When called without arguments, returns the stored value.
When called with a function argument, applies the function and generates a new Pipeline instance.

## Type Parameters

### T

`T`

The type of value being processed in the pipeline

## Call Signature

> **Pipeline**(): `T`

Defined in: [Tool/createPipeline.ts:8](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/Tool/createPipeline.ts#L8)

Interface representing a pipeline.
When called without arguments, returns the stored value.
When called with a function argument, applies the function and generates a new Pipeline instance.

### Returns

`T`

## Call Signature

> **Pipeline**\<`U`\>(`transformer`): `Pipeline`\<`U`\>

Defined in: [Tool/createPipeline.ts:9](https://github.com/riya-amemiya/UMT/blob/11a045e9378b031ef60720d5f775e6fa3181dd3a/package/main/src/Tool/createPipeline.ts#L9)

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
