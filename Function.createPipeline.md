[umt](../wiki/globals) / createPipeline

# Function: createPipeline()

> **createPipeline**\<`T`\>(`initialValue`): [`Pipeline`](../wiki/Interface.Pipeline)\<`T`\>

Defined in: [Tool/createPipeline.ts:21](https://github.com/riya-amemiya/UMT/blob/d192f5e778066dfa5aab63eccc32f57b03c4d6c8/package/main/src/Tool/createPipeline.ts#L21)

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
