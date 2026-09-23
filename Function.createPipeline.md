[umt](../wiki/globals) / createPipeline

# Function: createPipeline()

> **createPipeline**\<`T`\>(`initialValue`): [`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Defined in: [Tool/createPipeline.ts:21](https://github.com/riya-amemiya/UMT/blob/30eba28d0a52ad9af9796b274fa4223fbfcc94c0/package/main/src/Tool/createPipeline.ts#L21)

Function that creates a Pipeline instance

## Type Parameters

### T

`T`

The type of value being processed in the pipeline

## Parameters

### initialValue

`T`

Initial value to start the pipeline

## Returns

[`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Pipeline instance

## Example

```ts
const pipeline = createPipeline(1);
pipeline(); // 1
pipeline((x) => x + 1)(); // 2
```
