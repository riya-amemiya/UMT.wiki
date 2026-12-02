[umt](../wiki/globals) / Deferred

# Interface: Deferred\<T\>

Defined in: [Async/defer.ts:4](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Async/defer.ts#L4)

A deferred promise with externally accessible resolve and reject

## Type Parameters

### T

`T`

## Properties

### promise

> **promise**: `Promise`\<`T`\>

Defined in: [Async/defer.ts:5](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Async/defer.ts#L5)

***

### reject

> **reject**: (`reason?`) => `void`

Defined in: [Async/defer.ts:7](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Async/defer.ts#L7)

#### Parameters

##### reason?

`unknown`

#### Returns

`void`

***

### resolve

> **resolve**: (`value`) => `void`

Defined in: [Async/defer.ts:6](https://github.com/riya-amemiya/UMT/blob/8041f41a19cccb2f138fc5f81a61693b69979181/package/main/src/Async/defer.ts#L6)

#### Parameters

##### value

`T` \| `PromiseLike`\<`T`\>

#### Returns

`void`
